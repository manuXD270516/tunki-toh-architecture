# Propuesta de Migracion Arquitectonica - Tunki TOH
## Microservicios de Business y Product para Alta Concurrencia

**Fecha:** 2026-03-02
**Version:** 1.0
**Autor:** Equipo de Arquitectura

> **NOTA (2026-03-12):** Este documento es la propuesta v1 (19→4 MS) — **HISTORICO**. La propuesta vigente es **v3.4 (18→15 MS)**: [`migration-proposal-v3.md`](migration-proposal-v3.md).

---

## 1. RESUMEN EJECUTIVO

### 1.1 Problema Actual
El ecosistema Tunki TOH tiene 19 microservicios activos distribuidos en 3 capas (UX/BFF, Gateway, Domain) con las siguientes problemáticas:

- **Duplicación de lógica de negocio** entre capas UX y Domain (ej: pagos en `ux-cmd-toh-apigee` y `ux-payment-toh`)
- **Servicio legacy crítico** (`ext-foh` en Java 8/Spring Boot 2.3) con 11+ integraciones
- **Sin resiliencia generalizada** (solo 1 de 19 servicios tiene circuit breaker)
- **Timeouts de 100s** en llamadas a Core Bank → inaceptable para concurrencia
- **Pool de conexiones limitado** (MySQL max=10, sin read replicas)
- **Acoplamiento fuerte** entre capas UX→Gateway→FOH sin abstracción de negocio

### 1.2 Objetivo
Migrar a una arquitectura de **2 microservicios centrales** (Business + Product) que:
- Consoliden la lógica de negocio dispersa
- Soporten **alta concurrencia transaccional** (>1000 TPS target)
- Mantengan el frontend existente sin cambios
- Implementen patrones de resiliencia y escalabilidad

### 1.3 Estrategia
**Strangler Fig Pattern** con migración incremental en 6 fases, priorizando Product (read-heavy, menor riesgo) antes que Business (write-heavy, mayor impacto).

---

## 2. ARQUITECTURA TO-BE (Target State)

### 2.1 Vista de Alto Nivel

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CLIENTE MÓVIL / WEB                            │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────────────┐
│                          API GATEWAY (Apigee)                          │
│              Rate Limiting │ Auth │ Routing │ Throttling               │
└───────┬──────────┬─────────────┬──────────────┬────────────────────────┘
        │          │             │              │
   ┌────▼────┐ ┌───▼───┐  ┌─────▼─────┐  ┌────▼──────┐
   │UX-CMD   │ │UX-QRY │  │UX-QRY-EECC│  │UX-PAYMENT │  ... (BFF layer
   │TOH-API  │ │TOH-API│  │           │  │   TOH     │      sin cambios
   └────┬────┘ └───┬───┘  └─────┬─────┘  └────┬──────┘      inicialmente)
        │          │             │              │
   ─────┼──────────┼─────────────┼──────────────┼─── Anti-Corruption Layer
        │          │             │              │
┌───────▼──────────▼─────────────▼──────────────▼────────────────────────┐
│                                                                        │
│  ┌──────────────────────────┐  ┌─────────────────────────────────────┐ │
│  │   PRODUCT MICROSERVICE   │  │    BUSINESS MICROSERVICE            │ │
│  │   (Read-Heavy / Query)   │  │    (Write-Heavy / Transactional)    │ │
│  │                          │  │                                     │ │
│  │  ┌────────────────────┐  │  │  ┌─────────────────────────────┐   │ │
│  │  │ Product Catalog    │  │  │  │ Payment Orchestrator        │   │ │
│  │  │ Card Statements    │  │  │  │ Card Operations             │   │ │
│  │  │ Campaigns          │  │  │  │ Cash Advance/Credit         │   │ │
│  │  │ Card Details       │  │  │  │ Installment Plans           │   │ │
│  │  │ Ahorroh (Savings)  │  │  │  │ PIN Management              │   │ │
│  │  │ Customer Info      │  │  │  │ OTP Orchestration           │   │ │
│  │  │ Transaction History│  │  │  │ Credit Line                 │   │ │
│  │  └────────┬───────────┘  │  │  │ Debit Billing               │   │ │
│  │           │              │  │  └─────────────┬───────────────┘   │ │
│  │  ┌────────▼───────────┐  │  │  ┌─────────────▼───────────────┐   │ │
│  │  │  Read Model Cache  │  │  │  │  Event Publisher (Outbox)   │   │ │
│  │  │  (Redis Cluster)   │  │  │  │  (Transactional Outbox)     │   │ │
│  │  └────────────────────┘  │  │  └─────────────────────────────┘   │ │
│  └──────────────────────────┘  └─────────────────────────────────────┘ │
│                                                                        │
│                    DOMAIN LAYER (New)                                   │
└───────────┬───────────────────────────────┬────────────────────────────┘
            │                               │
   ┌────────▼────────┐            ┌─────────▼──────────┐
   │  FOH Adapter    │            │  Event Bus          │
   │  (Anti-Corr.)   │            │  (GCP PubSub /      │
   │                 │            │   Kafka)             │
   └────────┬────────┘            └─────────┬──────────┘
            │                               │
   ┌────────▼────────┐            ┌─────────▼──────────┐
   │  FOH Core Bank  │            │  Notification Svc   │
   │  (External)     │            │  ext-foh (migrado)   │
   └─────────────────┘            └────────────────────┘
```

### 2.2 Bounded Contexts Definidos

```
┌─────────────────────────────────────────────────────────────────┐
│                    PRODUCT CONTEXT                               │
│  (Read-Heavy / Eventually Consistent / Cacheable)               │
│                                                                 │
│  Aggregates:                                                    │
│  ├── ProductCatalog (lista de productos disponibles)            │
│  ├── CardStatement (estados de cuenta, ciclos facturación)      │
│  ├── Campaign (campañas, promociones, line increase)            │
│  ├── CardDetail (datos de tarjeta encriptados)                  │
│  ├── SavingsAccount (balance, detalles, movimientos AhorroH)   │
│  ├── CustomerProfile (info cliente, validación)                 │
│  └── TransactionHistory (historial de movimientos)              │
│                                                                 │
│  Replaces: ux-toh, gw-qproducts, ux-qry-toh, gw-qry-toh,     │
│            ux-qry-eecc, gw-qry-eecc, ux-ahorroh,              │
│            gw-qry-ahorroh, ux-details-toh, domain-details-toh  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   BUSINESS CONTEXT                              │
│  (Write-Heavy / Strongly Consistent / Transactional)            │
│                                                                 │
│  Aggregates:                                                    │
│  ├── Payment (OhPay, Ahorramas, Débito, validación)            │
│  ├── CardOperation (configuración, bloqueo, activación)         │
│  ├── CashAdvance (avance efectivo, simulación)                  │
│  ├── CashCredit (crédito efectivo, Disef/MaxiCash)             │
│  ├── InstallmentPlan (pase a cuotas)                            │
│  ├── CreditLine (incremento de línea)                           │
│  ├── PinManagement (cambio PIN con encriptación)                │
│  ├── DeferPayment (aplazamiento, reprogramación)                │
│  └── OtpOrchestration (generación, validación OTP)             │
│                                                                 │
│  Replaces: ux-cmd-toh, gw-cmd-toh, ux-payment-toh,            │
│            domain-payment-toh, ux-operations-toh,               │
│            domain-operations-toh                                │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     AUTH CONTEXT                                │
│  (Cross-Cutting / High-Availability / Stateless)                │
│                                                                 │
│  Aggregates:                                                    │
│  ├── TokenManagement (FOH OAuth tokens, cache)                  │
│  ├── SessionManagement (Redis sessions)                         │
│  └── OtpValidation (verificación OTP)                           │
│                                                                 │
│  Refactors: gw-auth-foh (optimizado, no reemplazado)           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                  INTEGRATION CONTEXT                            │
│  (Event-Driven / Async / Anti-Corruption Layer)                 │
│                                                                 │
│  Aggregates:                                                    │
│  ├── FohAdapter (comunicación Core Bank)                        │
│  ├── NotificationPublisher (PubSub events)                      │
│  ├── CashOutProcessor (confirmaciones cashout)                  │
│  └── InteroperabilityAdapter (transferencias inter-banco)       │
│                                                                 │
│  Replaces: ext-foh (migrado a Java 21)                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. DISEÑO TÉCNICO - PRODUCT MICROSERVICE

### 3.1 Stack Tecnológico

```yaml
runtime:
  java: 21
  framework: Spring Boot 3.5.x
  web: Spring WebFlux (reactive) + Netty
  build: Maven

dependencies:
  core:
    - spring-boot-starter-webflux          # Reactive HTTP (non-blocking)
    - spring-boot-starter-data-r2dbc       # Reactive DB access
    - spring-boot-starter-data-redis-reactive  # Reactive Redis
    - spring-boot-starter-actuator         # Monitoring
    - spring-boot-starter-validation       # Input validation

  resilience:
    - spring-cloud-starter-circuitbreaker-resilience4j
    - resilience4j-reactor                 # Reactive circuit breaker
    - resilience4j-timelimiter             # Timeout control

  caching:
    - spring-boot-starter-cache
    - caffeine                             # L1 local cache
    - redisson-spring-boot-starter         # L2 distributed cache

  observability:
    - micrometer-registry-prometheus       # Metrics
    - micrometer-tracing-bridge-otel       # Distributed tracing
    - opentelemetry-exporter-otlp          # OTLP export
    - logstash-logback-encoder             # Structured logging

  security:
    - tunki-encrypt-util: 2.1.1            # RSA+AES (reutilizar)
    - jjwt: 0.12.1                         # JWT handling

  internal_libs:
    - tunki-common: 1.5.x                  # Reutilizar
    - foh-response-validator: 3.18.x       # Reutilizar
```

### 3.2 Arquitectura de Componentes

```
us-product-toh/
├── pom.xml
├── src/main/java/pe/indigital/tunki/product/
│   │
│   ├── ProductApplication.java
│   │
│   ├── config/
│   │   ├── WebFluxConfig.java              # CORS, codecs, converters
│   │   ├── RedisConfig.java                # Redis Cluster + Caffeine L1
│   │   ├── SecurityConfig.java             # Header validation, rate limit
│   │   ├── ResilienceConfig.java           # Circuit breakers per downstream
│   │   ├── RetrofitConfig.java             # Non-blocking HTTP clients
│   │   ├── R2dbcConfig.java                # Reactive DB (si se necesita)
│   │   ├── CacheConfig.java                # Multi-level cache strategy
│   │   └── ObservabilityConfig.java        # Tracing, metrics
│   │
│   ├── api/                                # ── INBOUND ADAPTERS ──
│   │   ├── rest/
│   │   │   ├── ProductController.java      # GET /product/v1/catalog
│   │   │   ├── CardStatementController.java # GET /product/v1/statements/*
│   │   │   ├── CampaignController.java     # GET /product/v1/campaigns
│   │   │   ├── CardDetailController.java   # POST /product/v1/card/data
│   │   │   ├── SavingsController.java      # POST /product/v1/savings/*
│   │   │   ├── CustomerController.java     # GET /product/v1/customer
│   │   │   └── TransactionController.java  # GET /product/v1/transactions
│   │   │
│   │   ├── dto/
│   │   │   ├── request/                    # Request DTOs (validados)
│   │   │   └── response/                   # Response DTOs (inmutables)
│   │   │
│   │   └── mapper/
│   │       └── ApiMapper.java              # MapStruct: DTO ↔ Domain
│   │
│   ├── domain/                             # ── CORE DOMAIN ──
│   │   ├── model/
│   │   │   ├── ProductCatalog.java         # Aggregate Root
│   │   │   ├── CardStatement.java          # Aggregate Root
│   │   │   ├── Campaign.java               # Aggregate Root
│   │   │   ├── CardDetail.java             # Value Object (encrypted)
│   │   │   ├── SavingsAccount.java         # Aggregate Root
│   │   │   ├── CustomerProfile.java        # Aggregate Root
│   │   │   ├── TransactionHistory.java     # Aggregate Root
│   │   │   └── BillingCycle.java           # Value Object
│   │   │
│   │   ├── port/
│   │   │   ├── input/                      # Use Cases (interfaces)
│   │   │   │   ├── GetProductCatalogUseCase.java
│   │   │   │   ├── GetCardStatementsUseCase.java
│   │   │   │   ├── GetCampaignsUseCase.java
│   │   │   │   ├── GetCardDetailUseCase.java
│   │   │   │   ├── GetSavingsAccountUseCase.java
│   │   │   │   ├── GetCustomerUseCase.java
│   │   │   │   └── GetTransactionHistoryUseCase.java
│   │   │   │
│   │   │   └── output/                     # Driven Ports (interfaces)
│   │   │       ├── FohProductPort.java
│   │   │       ├── FohStatementPort.java
│   │   │       ├── FohCampaignPort.java
│   │   │       ├── FohCardDetailPort.java
│   │   │       ├── FohSavingsPort.java
│   │   │       ├── FohCustomerPort.java
│   │   │       ├── FohTransactionPort.java
│   │   │       ├── AuthTokenPort.java
│   │   │       └── CachePort.java
│   │   │
│   │   └── service/                        # Use Case Implementations
│   │       ├── ProductCatalogService.java
│   │       ├── CardStatementService.java
│   │       ├── CampaignService.java
│   │       ├── CardDetailService.java
│   │       ├── SavingsAccountService.java
│   │       ├── CustomerService.java
│   │       └── TransactionHistoryService.java
│   │
│   ├── infrastructure/                     # ── OUTBOUND ADAPTERS ──
│   │   ├── foh/                            # FOH Core Bank Adapter
│   │   │   ├── client/
│   │   │   │   ├── FohWebClient.java       # Reactive WebClient to FOH
│   │   │   │   ├── FohRequestEncryptor.java # RSA+AES encryption
│   │   │   │   └── FohResponseDecryptor.java
│   │   │   │
│   │   │   ├── adapter/
│   │   │   │   ├── FohProductAdapter.java   # implements FohProductPort
│   │   │   │   ├── FohStatementAdapter.java # implements FohStatementPort
│   │   │   │   ├── FohCampaignAdapter.java
│   │   │   │   ├── FohCardDetailAdapter.java
│   │   │   │   ├── FohSavingsAdapter.java
│   │   │   │   ├── FohCustomerAdapter.java
│   │   │   │   └── FohTransactionAdapter.java
│   │   │   │
│   │   │   ├── dto/                        # FOH-specific DTOs
│   │   │   │   ├── FohProductResponse.java
│   │   │   │   └── ...
│   │   │   │
│   │   │   └── mapper/
│   │   │       └── FohMapper.java          # FOH DTO ↔ Domain
│   │   │
│   │   ├── auth/
│   │   │   └── AuthTokenAdapter.java       # Calls gw-auth-foh (cached)
│   │   │
│   │   ├── cache/
│   │   │   ├── MultiLevelCacheAdapter.java # L1(Caffeine)+L2(Redis)
│   │   │   ├── CacheKeyGenerator.java
│   │   │   └── CacheEvictionStrategy.java
│   │   │
│   │   └── interceptor/
│   │       ├── HeaderPropagationFilter.java
│   │       ├── MdcContextFilter.java
│   │       └── MetricsFilter.java
│   │
│   └── shared/
│       ├── exception/
│       │   ├── ProductNotFoundException.java
│       │   ├── FohConnectionException.java
│       │   ├── CacheException.java
│       │   └── GlobalExceptionHandler.java
│       │
│       └── util/
│           ├── EncryptionUtil.java
│           └── HeaderConstants.java
│
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-qa.yml
│   ├── application-uat.yml
│   └── application-prod.yml
│
└── src/test/
    ├── java/.../
    │   ├── unit/          # Domain + Service tests
    │   ├── integration/   # Adapter tests with WireMock
    │   └── contract/      # Consumer-driven contract tests
    └── resources/
        └── wiremock/      # FOH mock responses
```

### 3.3 Endpoints Consolidados del Product Microservice

```yaml
# ═══════════════════════════════════════════════════════════
# PRODUCT MICROSERVICE - API CONTRACT
# Base Path: /product/v1
# ═══════════════════════════════════════════════════════════

# ── CATALOG ──────────────────────────────────────────────
GET  /product/v1/catalog
  # Replaces: gw-qproducts POST /gateway/qproducts/v1
  Headers: X-User-Id, X-Auth-Foh
  Response: List<ProductDetail>
  Cache: L2 Redis (TTL: 60min, key: user:{userId}:products)
  Circuit Breaker: foh-products-cb (failureRate: 50%, wait: 30s)

# ── CAMPAIGNS ────────────────────────────────────────────
GET  /product/v1/campaigns
  # Replaces: ux-qry-toh GET /q-toh/v1/campaigns
  Headers: X-User-Id, X-App-Version
  Response: CampaignResponse
  Cache: L1 Caffeine (TTL: 5min) + L2 Redis (TTL: 30min)

GET  /product/v1/campaigns/amounts?cashAdvanceType={type}
  # Replaces: ux-qry-toh GET /q-toh/v1/campaign-amounts
  Response: CampaignAmounts

# ── CUSTOMER ─────────────────────────────────────────────
GET  /product/v1/customer
  # Replaces: ux-qry-toh GET /q-toh/v1/customer
  Headers: X-User-Id
  Response: Customer
  Cache: L2 Redis (TTL: 10min)

GET  /product/v1/customer/validation
  # Replaces: ux-qry-toh GET /q-toh/v1/customer/validation
  Response: CustomerValidation

# ── CARD STATEMENTS (EECC) ───────────────────────────────
GET  /product/v1/statements/details
  # Replaces: ux-qry-eecc GET /q-cards-toh/v1/card-statements/details
  Headers: X-User-Id, X-Auth-Foh
  Response: DetailsResponse

GET  /product/v1/statements/billing-cycles
  # Replaces: ux-qry-eecc GET /q-cards-toh/v1/card-statements/billing-cycles
  Response: BillingCycleResponse

GET  /product/v1/statements/{statementId}/consolidated
  # Replaces: consolidated-details endpoint
  Query: type
  Response: ConsolidatedDetailsResponse

GET  /product/v1/statements/{statementId}/groups
  # Replaces: group-details endpoint
  Response: GroupResponse

GET  /product/v1/statements/{statementId}/pdf
  # Replaces: pdf-link endpoint
  Response: PdfLinkResponse

# ── CARD DETAILS ─────────────────────────────────────────
POST /product/v1/card/data
  # Replaces: ux-details-toh POST /detail/toh/v1/card/data
  Headers: X-User-Id
  Request: CardDataRequest
  Response: CardData (encrypted)
  Security: OTP validation required

# ── SAVINGS (AHORROH) ───────────────────────────────────
POST /product/v1/savings/balance
  # Replaces: ux-ahorroh POST /ahorroh/v2/balance
  Request: SavingsRequest
  Response: SavingsBalance

POST /product/v1/savings/details
  # Replaces: ux-ahorroh POST /ahorroh/v2/details
  Response: SavingsDetail

POST /product/v1/savings/movements
  # Replaces: ux-ahorroh POST /ahorroh/v2/movements
  Response: SavingsMovements

# ── TRANSACTIONS ─────────────────────────────────────────
GET  /product/v1/transactions
  # Replaces: ux-qry-toh GET /q-toh/v1/transactions
  Headers: X-User-Id
  Query: page, size, from, to
  Response: Page<Transaction>
  Cache: L1 Caffeine (TTL: 2min)

# ── ADDITIONAL QUERIES ───────────────────────────────────
GET  /product/v1/quotas
  # Replaces: ux-qry-toh GET /q-toh/v1/quota
  Response: QuotaInfo

GET  /product/v1/installment-plans
  # Replaces: ux-qry-toh GET /q-toh/v1/installment-plans
  Response: InstallmentPlanList

GET  /product/v1/defer
  # Replaces: ux-qry-toh GET /q-toh/v1/defer
  Response: DeferOptions

GET  /product/v1/maxi-cash
  # Replaces: ux-qry-toh GET /q-toh/v1/maxi-cash
  Response: MaxiCashOptions

GET  /product/v1/card-config/check
  # Replaces: ux-qry-toh GET /q-toh/v1/card-config/check
  Response: CardConfigCheck

GET  /product/v1/banks/{disbursementType}
  # Replaces: gw-qry-toh GET /q-toh/v1/banks/{type}
  Response: List<Bank>
  Cache: L1 Caffeine (TTL: 24h) # Dato estático

GET  /product/v1/cards/review
  # Replaces: gw-qry-toh GET /q-toh/v1/cards/review
  Response: CardReviewList

GET  /product/v1/qualification
  # Replaces: gw-qry-toh GET /q-toh/v1/qualification
  Response: Qualification

GET  /product/v1/payment-detail
  # Replaces: ux-qry-toh GET /q-toh/v1/payment-detail
  Response: PaymentDetailResponse
```

### 3.4 Estrategia de Caché Multi-Nivel

```java
/**
 * Estrategia de caché L1 (Local) + L2 (Distribuido)
 *
 * L1: Caffeine (in-memory, per-instance)
 *   - Ultra-baja latencia (<1ms)
 *   - TTL corto (2-5min) para evitar stale data
 *   - Max entries: 10,000
 *
 * L2: Redis Cluster
 *   - Compartido entre instancias
 *   - TTL medio-largo (10min - 24h según tipo)
 *   - Serialización: Jackson con type info
 *
 * Flujo: Request → L1 hit? → return : L2 hit? → populate L1 + return : FOH call → populate L1+L2 + return
 */

// ═══ Configuración de TTLs por recurso ═══
//
// Recurso              │ L1 (Caffeine) │ L2 (Redis)  │ Justificación
// ─────────────────────┼───────────────┼─────────────┼──────────────────
// Products catalog     │ 10min         │ 60min       │ Cambia poco
// Campaigns            │ 5min          │ 30min       │ Configuración dinámica
// Customer profile     │ 2min          │ 10min       │ Puede cambiar por ops
// Card statements      │ —             │ 5min        │ Datos financieros sensibles
// Transaction history  │ 2min          │ 5min        │ Cambia con cada transacción
// Banks list           │ 24h           │ 24h         │ Dato estático
// Card config check    │ —             │ 3min        │ Puede cambiar por config
// Savings balance      │ —             │ 2min        │ Cambia frecuentemente
// Auth tokens          │ —             │ 299s        │ Token TTL de FOH
```

### 3.5 Circuit Breaker por Downstream

```yaml
# resilience4j configuration for Product Microservice
resilience4j:
  circuitbreaker:
    instances:
      foh-products:
        failure-rate-threshold: 50
        slow-call-rate-threshold: 80
        slow-call-duration-threshold: 5s      # vs 100s actual!
        sliding-window-size: 20
        minimum-number-of-calls: 10
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 5

      foh-statements:
        failure-rate-threshold: 50
        slow-call-duration-threshold: 8s       # PDF generation puede ser lento
        sliding-window-size: 15
        wait-duration-in-open-state: 20s

      foh-savings:
        failure-rate-threshold: 60
        slow-call-duration-threshold: 5s
        sliding-window-size: 10
        wait-duration-in-open-state: 15s

      auth-token:
        failure-rate-threshold: 30             # Más sensible (crítico)
        slow-call-duration-threshold: 3s
        sliding-window-size: 50
        wait-duration-in-open-state: 10s

  timelimiter:
    instances:
      foh-default:
        timeout-duration: 10s                  # vs 100s actual!
      foh-pdf:
        timeout-duration: 15s                  # PDF needs more time
      auth-token:
        timeout-duration: 5s

  retry:
    instances:
      foh-read:
        max-attempts: 3
        wait-duration: 500ms
        retry-exceptions:
          - java.net.ConnectException
          - java.net.SocketTimeoutException
        ignore-exceptions:
          - pe.indigital.tunki.product.shared.exception.FohBusinessException

      auth-token:
        max-attempts: 2
        wait-duration: 200ms

  bulkhead:
    instances:
      foh-default:
        max-concurrent-calls: 50               # Limitar presión sobre FOH
        max-wait-duration: 2s
      foh-statements:
        max-concurrent-calls: 30               # Statements son pesados
        max-wait-duration: 3s
```

---

## 4. DISEÑO TÉCNICO - BUSINESS MICROSERVICE

### 4.1 Stack Tecnológico

```yaml
runtime:
  java: 21
  framework: Spring Boot 3.5.x
  web: Spring WebMVC (thread-per-request + virtual threads)
  build: Maven

# NOTA: Business usa WebMVC (no WebFlux) porque:
# 1. Las transacciones financieras requieren consistencia fuerte
# 2. Virtual threads de Java 21 dan concurrencia sin complejidad reactiva
# 3. Mejor compatibilidad con transacciones ACID
# 4. Más fácil de debuggear flows de pago

dependencies:
  core:
    - spring-boot-starter-web               # MVC + Virtual Threads
    - spring-boot-starter-data-jpa          # Transactional persistence
    - spring-boot-starter-data-redis        # Distributed locking
    - spring-boot-starter-actuator
    - spring-boot-starter-validation
    - spring-boot-starter-aop               # Cross-cutting concerns

  database:
    - mysql-connector-j: 8.0.33
    - flyway-core                           # Schema migrations
    - flyway-mysql
    - HikariCP                              # Connection pooling (tuneado)

  resilience:
    - spring-cloud-starter-circuitbreaker-resilience4j
    - resilience4j-spring-boot3

  messaging:
    - spring-cloud-gcp-starter-pubsub       # Event publishing

  security:
    - tunki-encrypt-util: 2.1.1
    - encryption: 3.4.1                     # Foundation encryption
    - jjwt: 0.12.1

  observability:
    - micrometer-registry-prometheus
    - micrometer-tracing-bridge-otel
    - opentelemetry-exporter-otlp
    - logstash-logback-encoder

  internal_libs:
    - tunki-common: 1.5.x
    - foh-response-validator: 3.18.x
    - obfuscate: 3.3.0
```

### 4.2 Arquitectura de Componentes

```
us-business-toh/
├── pom.xml
├── src/main/java/pe/indigital/tunki/business/
│   │
│   ├── BusinessApplication.java
│   │   # spring.threads.virtual.enabled=true  ← CRITICAL para concurrencia
│   │
│   ├── config/
│   │   ├── WebMvcConfig.java
│   │   ├── DataSourceConfig.java           # HikariCP tuneado
│   │   ├── RedisConfig.java                # Distributed locks
│   │   ├── PubSubConfig.java               # Event publishing
│   │   ├── ResilienceConfig.java           # Circuit breakers
│   │   ├── EncryptionConfig.java           # RSA+AES beans
│   │   ├── RetryConfig.java                # Retry policies
│   │   ├── AsyncConfig.java                # Async event handlers
│   │   └── ObservabilityConfig.java
│   │
│   ├── api/                                # ── INBOUND ADAPTERS ──
│   │   ├── rest/
│   │   │   ├── PaymentController.java
│   │   │   ├── CardOperationController.java
│   │   │   ├── CashAdvanceController.java
│   │   │   ├── CashCreditController.java
│   │   │   ├── CreditLineController.java
│   │   │   ├── InstallmentPlanController.java
│   │   │   ├── DeferController.java
│   │   │   ├── PinController.java
│   │   │   ├── OtpController.java
│   │   │   ├── BankAccountController.java
│   │   │   └── SendingInfoController.java
│   │   │
│   │   ├── dto/request/
│   │   ├── dto/response/
│   │   └── mapper/ApiMapper.java
│   │
│   ├── domain/                             # ── CORE DOMAIN ──
│   │   │
│   │   ├── model/
│   │   │   ├── payment/
│   │   │   │   ├── Payment.java            # Aggregate Root
│   │   │   │   ├── PaymentMethod.java      # enum: OHPAY, AHORRAMAS, DEBIT
│   │   │   │   ├── PaymentStatus.java      # enum: PENDING, PROCESSING, COMPLETED, FAILED
│   │   │   │   ├── PaymentResult.java      # Value Object
│   │   │   │   └── DebitBilling.java        # Value Object
│   │   │   │
│   │   │   ├── card/
│   │   │   │   ├── CardOperation.java      # Aggregate Root
│   │   │   │   ├── CardConfig.java         # Value Object
│   │   │   │   └── CardOperationType.java  # enum
│   │   │   │
│   │   │   ├── cash/
│   │   │   │   ├── CashAdvance.java        # Aggregate Root
│   │   │   │   ├── CashCredit.java         # Aggregate Root
│   │   │   │   ├── CashSimulation.java     # Value Object
│   │   │   │   └── CreditLine.java         # Aggregate Root
│   │   │   │
│   │   │   ├── installment/
│   │   │   │   ├── InstallmentPlan.java    # Aggregate Root
│   │   │   │   └── DeferPayment.java       # Aggregate Root
│   │   │   │
│   │   │   ├── security/
│   │   │   │   ├── PinChange.java          # Aggregate Root
│   │   │   │   ├── PinAttemptCounter.java  # Value Object
│   │   │   │   └── OtpRequest.java         # Value Object
│   │   │   │
│   │   │   └── event/                      # Domain Events
│   │   │       ├── PaymentCompletedEvent.java
│   │   │       ├── PaymentFailedEvent.java
│   │   │       ├── CardConfigChangedEvent.java
│   │   │       ├── PinChangedEvent.java
│   │   │       └── CashAdvanceRequestedEvent.java
│   │   │
│   │   ├── port/
│   │   │   ├── input/                      # Use Cases
│   │   │   │   ├── ProcessPaymentUseCase.java
│   │   │   │   ├── GetPaymentDetailsUseCase.java
│   │   │   │   ├── ConfigureCardUseCase.java
│   │   │   │   ├── RequestCashAdvanceUseCase.java
│   │   │   │   ├── RequestCashCreditUseCase.java
│   │   │   │   ├── CreateInstallmentPlanUseCase.java
│   │   │   │   ├── ReschedulePaymentUseCase.java
│   │   │   │   ├── ChangePinUseCase.java
│   │   │   │   ├── GenerateOtpUseCase.java
│   │   │   │   ├── ApplyCreditLineUseCase.java
│   │   │   │   └── ValidateBankAccountUseCase.java
│   │   │   │
│   │   │   └── output/                     # Driven Ports
│   │   │       ├── FohPaymentPort.java
│   │   │       ├── FohCardOperationPort.java
│   │   │       ├── FohCashPort.java
│   │   │       ├── FohInstallmentPort.java
│   │   │       ├── FohPinPort.java
│   │   │       ├── AuthTokenPort.java
│   │   │       ├── OtpPort.java
│   │   │       ├── EventPublisherPort.java
│   │   │       ├── DistributedLockPort.java
│   │   │       └── TransactionLogPort.java
│   │   │
│   │   └── service/                        # Use Case Implementations
│   │       ├── PaymentOrchestrator.java     # SAGA pattern
│   │       ├── CardOperationService.java
│   │       ├── CashAdvanceService.java
│   │       ├── CashCreditService.java
│   │       ├── InstallmentPlanService.java
│   │       ├── DeferPaymentService.java
│   │       ├── PinManagementService.java
│   │       ├── OtpOrchestrationService.java
│   │       ├── CreditLineService.java
│   │       └── BankAccountService.java
│   │
│   ├── infrastructure/                     # ── OUTBOUND ADAPTERS ──
│   │   │
│   │   ├── foh/                            # FOH Core Bank Adapter
│   │   │   ├── client/
│   │   │   │   ├── FohHttpClient.java      # HTTP client with retry+CB
│   │   │   │   ├── FohRequestEncryptor.java
│   │   │   │   └── FohResponseValidator.java
│   │   │   │
│   │   │   ├── adapter/
│   │   │   │   ├── FohPaymentAdapter.java
│   │   │   │   ├── FohCardOperationAdapter.java
│   │   │   │   ├── FohCashAdapter.java
│   │   │   │   ├── FohInstallmentAdapter.java
│   │   │   │   └── FohPinAdapter.java
│   │   │   │
│   │   │   ├── dto/                        # FOH-specific DTOs
│   │   │   └── mapper/FohMapper.java
│   │   │
│   │   ├── auth/
│   │   │   └── AuthTokenAdapter.java
│   │   │
│   │   ├── otp/
│   │   │   └── OtpComponentAdapter.java    # Calls us-component-cmd-otp
│   │   │
│   │   ├── persistence/
│   │   │   ├── entity/
│   │   │   │   ├── TransactionLogEntity.java   # Audit log
│   │   │   │   └── IdempotencyKeyEntity.java   # Idempotency
│   │   │   │
│   │   │   ├── repository/
│   │   │   │   ├── TransactionLogRepository.java  # JPA
│   │   │   │   └── IdempotencyRepository.java
│   │   │   │
│   │   │   └── adapter/
│   │   │       └── TransactionLogAdapter.java
│   │   │
│   │   ├── lock/
│   │   │   └── RedisDistributedLockAdapter.java  # Prevents double-submit
│   │   │
│   │   ├── event/
│   │   │   ├── PubSubEventPublisher.java       # GCP PubSub
│   │   │   └── OutboxEventPublisher.java       # Transactional Outbox
│   │   │
│   │   └── interceptor/
│   │       ├── IdempotencyInterceptor.java     # Idempotency key check
│   │       ├── HeaderPropagationInterceptor.java
│   │       ├── MdcInterceptor.java
│   │       └── RateLimitInterceptor.java
│   │
│   └── shared/
│       ├── exception/
│       │   ├── PaymentException.java
│       │   ├── InsufficientFundsException.java
│       │   ├── CardBlockedException.java
│       │   ├── OtpValidationException.java
│       │   ├── DuplicateTransactionException.java
│       │   ├── FohConnectionException.java
│       │   └── GlobalExceptionHandler.java
│       │
│       └── util/
│           ├── EncryptionUtil.java
│           ├── IdempotencyKeyGenerator.java
│           └── TimeRestrictionValidator.java  # 08:00-23:00 validation
```

### 4.3 Endpoints Consolidados del Business Microservice

```yaml
# ═══════════════════════════════════════════════════════════
# BUSINESS MICROSERVICE - API CONTRACT
# Base Path: /business/v1
# ═══════════════════════════════════════════════════════════

# ── PAYMENTS ─────────────────────────────────────────────
POST /business/v1/payment/ohpay
  # Replaces: ux-cmd POST /c-toh/v1/payment/ohpay
  #           ux-payment POST /payment/toh/v2/ohpay
  Headers: X-User-Id, X-Idempotency-Key (required)
  Request: PaymentRequest { amount, cardId, sourceAccountId }
  Response: PaymentResult { transactionId, status, timestamp }
  Distributed Lock: user:{userId}:payment (TTL: 30s)
  Idempotency: idempotency_keys table (TTL: 24h)

POST /business/v1/payment/ahorramas
  # Replaces: ux-cmd POST /c-toh/v1/payment/ahorramas
  #           ux-payment POST /payment/toh/v2/ahorramas
  Headers: X-User-Id, X-Idempotency-Key
  Request: PaymentRequest
  Response: PaymentResult

POST /business/v1/payment/debit/billing
  # Replaces: ux-payment POST /payment/toh/v2/debit/billing
  Request: DebitBillingRequest
  Response: DebitBillingResponse

GET  /business/v1/payment/debit/confirmation/{orderNumber}
  # Replaces: ux-payment GET /payment/toh/v2/debit/confirmation/{orderNumber}
  Response: DebitConfirmation

GET  /business/v1/payment/details?paymentType={type}
  # Replaces: ux-payment GET /payment/toh/v2/details
  Response: PaymentDetailResponse

GET  /business/v1/payment/accounts
  # Replaces: ux-payment GET /payment/toh/v2/accounts
  Response: PaymentMethodResponse

POST /business/v1/payment/validation/next-step
  # Replaces: domain-payment POST validation/next-step
  Request: NextStepRequest
  Response: NextStepResponse

# ── CARD OPERATIONS ──────────────────────────────────────
POST /business/v1/card/config
  # Replaces: ux-cmd POST /c-toh/v1/config
  #           gw-cmd POST /v1/ctoh/config
  Headers: X-User-Id
  Request: CardConfigRequest
  Response: CardConfigResponse
  Events: CardConfigChangedEvent → PubSub

POST /business/v1/card/operation
  # Replaces: gw-cmd POST /v1/ctoh/operation
  Request: CardOperationRequest
  Response: CardOperationResponse

# ── CASH ADVANCE ─────────────────────────────────────────
POST /business/v1/cash-advance
  # Replaces: gw-cmd POST /v1/ctoh/cash-advance
  Headers: X-User-Id, X-Idempotency-Key
  Request: CashAdvanceRequest
  Response: CashAdvanceResponse
  Events: CashAdvanceRequestedEvent

POST /business/v1/cash-advance/simulation
  # Replaces: gw-cmd POST /v1/ctoh/cash-advance/simulation
  Request: CashAdvanceSimulationRequest
  Response: CashAdvanceSimulation

# ── CASH CREDIT (Disef/MaxiCash) ────────────────────────
POST /business/v1/cash-credit
  # Replaces: gw-cmd POST /v1/ctoh/cash-credit
  Headers: X-User-Id, X-Idempotency-Key
  Request: CashCreditRequest
  Response: CashCreditResponse

POST /business/v1/cash-credit/simulation
  # Replaces: gw-cmd POST /v1/ctoh/cash-credit/simulation
  Request: CashCreditSimulationRequest
  Response: CashCreditSimulation

# ── INSTALLMENT PLAN (Pase a cuotas) ────────────────────
POST /business/v1/installment-plan
  # Replaces: gw-cmd POST /v1/ctoh/installment-plan
  Headers: X-User-Id, X-Idempotency-Key
  Request: InstallmentPlanRequest
  Response: InstallmentPlanResponse

# ── DEFER (Aplazamiento) ────────────────────────────────
POST /business/v1/defer/reschedule
  # Replaces: gw-cmd POST /v1/c-toh/defer/reschedule
  Headers: X-User-Id, X-Idempotency-Key
  Request: RescheduleRequest
  Response: RescheduleResponse

# ── CREDIT LINE ──────────────────────────────────────────
POST /business/v1/credit-line
  # Replaces: gw-cmd POST /v1/ctoh/credit-line
  Headers: X-User-Id, X-Idempotency-Key
  Request: CreditLineRequest
  Response: CreditLineResponse

# ── PIN MANAGEMENT ───────────────────────────────────────
POST /business/v1/pin/change
  # Replaces: ux-operations POST /operations-toh/v1/pin/change
  #           domain-operations POST /domain/operation/toh/v1/pin/change
  Headers: X-User-Id
  Request: PinChangeRequest { encryptedCurrentPin, encryptedNewPin, otpId }
  Response: PinChangeResponse
  Security: RSA+AES encryption, attempt counter (max 3)
  Circuit Breaker: foh-pin-cb
  Events: PinChangedEvent

# ── OTP ──────────────────────────────────────────────────
POST /business/v1/otp/generate
  # Replaces: ux-cmd POST /c-toh/v1/otp
  Headers: X-User-Id
  Request: GenerateOtpRequest
  Response: OtpResponse

# ── BANK ACCOUNT ─────────────────────────────────────────
POST /business/v1/bank-account/validate
  # Replaces: ux-cmd POST /c-toh/v1/bank-account/validate
  Request: BankAccountValidateRequest
  Response: BankAccountValidateResponse

POST /business/v1/bank-account/detail
  # Replaces: gw-cmd POST /v1/ctoh/bank-account/detail
  Request: BankAccountDetailRequest
  Response: BankAccountDetailResponse

# ── SENDING INFORMATION ──────────────────────────────────
POST /business/v1/sending-info
  # Replaces: gw-cmd POST /v1/ctoh/sending-information
  Request: SendingInfoRequest
  Response: SendingInfoResponse

# ── AUTH (Delegated) ─────────────────────────────────────
POST /business/v1/sign-in
  # Replaces: ux-cmd POST /c-toh/v1/sign-in
  Headers: X-User-Id, X-App-Config
  Response: AccessTokenResponse
```

### 4.4 Payment Orchestrator (SAGA Pattern)

```java
/**
 * Payment Orchestrator implementa el Saga Pattern para transacciones de pago.
 *
 * Flujo:
 * 1. Validar idempotency key
 * 2. Adquirir distributed lock (Redis)
 * 3. Validar restricciones horarias
 * 4. Obtener token FOH (cached)
 * 5. Encriptar request
 * 6. Ejecutar pago en FOH Core Bank
 * 7. Registrar transaction log
 * 8. Publicar evento (async)
 * 9. Liberar lock
 *
 * Compensación (rollback):
 * - Si paso 6 falla: log + evento PaymentFailed
 * - Si paso 7 falla: retry async (outbox pattern)
 * - Si paso 8 falla: retry async (outbox pattern)
 *
 * Idempotency:
 * - X-Idempotency-Key header obligatorio en todos los POSTs transaccionales
 * - Key almacenada en MySQL con TTL de 24h
 * - Si la key ya existe, retorna la respuesta original cacheada
 */

// Pseudocódigo del flujo principal:
//
// @Transactional
// public PaymentResult processPayment(PaymentRequest request, String idempotencyKey) {
//
//     // 1. Check idempotency
//     Optional<PaymentResult> cached = idempotencyRepo.findByKey(idempotencyKey);
//     if (cached.isPresent()) return cached.get();
//
//     // 2. Acquire distributed lock
//     String lockKey = "payment:" + request.getUserId();
//     boolean locked = distributedLock.tryAcquire(lockKey, 30, SECONDS);
//     if (!locked) throw new ConcurrentPaymentException();
//
//     try {
//         // 3. Validate time restrictions
//         timeRestrictionValidator.validate(); // 08:00-23:00
//
//         // 4. Get FOH token
//         String token = authTokenPort.getToken(request.getUserId()); // cached
//
//         // 5. Encrypt + Execute
//         FohPaymentRequest fohReq = encryptor.encrypt(request);
//         FohPaymentResponse fohResp = fohPaymentPort.execute(token, fohReq);
//
//         // 6. Build result
//         PaymentResult result = PaymentResult.from(fohResp);
//
//         // 7. Persist idempotency + audit
//         idempotencyRepo.save(idempotencyKey, result, Duration.ofHours(24));
//         transactionLogPort.log(request, result);
//
//         // 8. Publish event (async via outbox)
//         eventPublisher.publish(new PaymentCompletedEvent(result));
//
//         return result;
//
//     } finally {
//         distributedLock.release(lockKey);
//     }
// }
```

### 4.5 Configuración de Base de Datos (HikariCP Optimizado)

```yaml
# ═══ Business Microservice - DataSource Configuration ═══

spring:
  threads:
    virtual:
      enabled: true                           # Java 21 Virtual Threads

  datasource:
    url: jdbc:mysql://${DB_HOST}:${DB_PORT}/${DB_NAME}?useSSL=true&serverTimezone=America/Lima
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver

    hikari:
      pool-name: BusinessPool
      maximum-pool-size: 50                   # vs 10 actual (5x increase)
      minimum-idle: 10                        # vs 2 actual
      idle-timeout: 300000                    # 5min (vs 60s actual)
      max-lifetime: 1800000                   # 30min (vs 3600s actual)
      connection-timeout: 5000                # 5s (vs 10s actual)
      validation-timeout: 3000
      leak-detection-threshold: 60000         # Detect connection leaks

      # Performance tuning
      data-source-properties:
        cachePrepStmts: true
        prepStmtCacheSize: 250
        prepStmtCacheSqlLimit: 2048
        useServerPrepStmts: true
        useLocalSessionState: true
        rewriteBatchedStatements: true
        cacheResultSetMetadata: true
        cacheServerConfiguration: true
        elideSetAutoCommits: true
        maintainTimeStats: false

  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        jdbc:
          batch_size: 25
          fetch_size: 50                      # vs 10 actual
        order_inserts: true
        order_updates: true
        generate_statistics: false

  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
```

### 4.6 Schema de BD para Business Microservice

```sql
-- ═══ Flyway Migration: V1__create_business_tables.sql ═══

-- Idempotency Keys (prevent duplicate transactions)
CREATE TABLE idempotency_keys (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    idempotency_key VARCHAR(128) NOT NULL UNIQUE,
    operation_type VARCHAR(50) NOT NULL,
    user_id VARCHAR(50) NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    response_payload JSON,
    status ENUM('PROCESSING', 'COMPLETED', 'FAILED') NOT NULL DEFAULT 'PROCESSING',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    INDEX idx_idempotency_key (idempotency_key),
    INDEX idx_user_expires (user_id, expires_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Transaction Audit Log
CREATE TABLE transaction_log (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    transaction_id VARCHAR(64) NOT NULL UNIQUE,
    user_id VARCHAR(50) NOT NULL,
    operation_type VARCHAR(50) NOT NULL,
    payment_method VARCHAR(30),
    amount DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'PEN',
    status ENUM('INITIATED', 'PROCESSING', 'COMPLETED', 'FAILED', 'COMPENSATED') NOT NULL,
    foh_reference_id VARCHAR(100),
    error_code VARCHAR(20),
    error_message VARCHAR(500),
    request_payload JSON,
    response_payload JSON,
    ip_address VARCHAR(45),
    device_info VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_transaction_id (transaction_id),
    INDEX idx_status_created (status, created_at),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Outbox Events (Transactional Outbox Pattern)
CREATE TABLE outbox_events (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    aggregate_id VARCHAR(64) NOT NULL,
    aggregate_type VARCHAR(50) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSON NOT NULL,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    published_at TIMESTAMP NULL,
    retry_count INT NOT NULL DEFAULT 0,
    max_retries INT NOT NULL DEFAULT 5,
    INDEX idx_unpublished (published, created_at),
    INDEX idx_aggregate (aggregate_type, aggregate_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- PIN Attempt Counter (migrado de domain-operations)
CREATE TABLE pin_attempt_counter (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL UNIQUE,
    attempt_count INT NOT NULL DEFAULT 0,
    last_attempt_at TIMESTAMP,
    locked_until TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_locked (user_id, locked_until)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

---

## 5. PATRONES DE ALTA CONCURRENCIA

### 5.1 Resumen de Patrones Implementados

```
┌───────────────────────────────────────────────────────────────────┐
│                   PATRONES DE CONCURRENCIA                       │
│                                                                   │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │ Virtual Threads  │  │ Distributed Lock │  │ Idempotency    │  │
│  │ (Java 21)        │  │ (Redis SETNX)    │  │ Key Pattern    │  │
│  │                  │  │                  │  │                │  │
│  │ • 1000+ threads  │  │ • Prevent double │  │ • Dedup POSTs  │  │
│  │   sin overhead   │  │   submit         │  │ • Response     │  │
│  │ • I/O-bound ops  │  │ • TTL: 30s       │  │   caching      │  │
│  │ • Spring Boot    │  │ • Retry backoff  │  │ • TTL: 24h     │  │
│  │   native support │  │                  │  │                │  │
│  └─────────────────┘  └──────────────────┘  └────────────────┘  │
│                                                                   │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │ Circuit Breaker  │  │ Bulkhead         │  │ Rate Limiting  │  │
│  │ (Resilience4j)   │  │ (Semaphore)      │  │ (Token Bucket) │  │
│  │                  │  │                  │  │                │  │
│  │ • Per downstream │  │ • Max concurrent │  │ • Per user     │  │
│  │ • Fallback cache │  │   calls to FOH   │  │ • Per endpoint │  │
│  │ • Half-open      │  │ • Prevent saturat│  │ • Sliding      │  │
│  │   auto-recovery  │  │   ion of Core Bk │  │   window       │  │
│  └─────────────────┘  └──────────────────┘  └────────────────┘  │
│                                                                   │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │ Multi-Level     │  │ Transactional    │  │ Async Event    │  │
│  │ Cache           │  │ Outbox           │  │ Processing     │  │
│  │                 │  │                  │  │                │  │
│  │ • L1: Caffeine  │  │ • Atomic event   │  │ • PubSub       │  │
│  │ • L2: Redis     │  │   publishing     │  │ • Non-blocking │  │
│  │ • Read-through  │  │ • Retry with     │  │ • Notifications│  │
│  │ • Write-behind  │  │   exponential    │  │   decoupled    │  │
│  └─────────────────┘  └──────────────────┘  └────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

### 5.2 Virtual Threads Configuration

```yaml
# application.yml - Business Microservice
spring:
  threads:
    virtual:
      enabled: true

# Tomcat configuration for virtual threads
server:
  tomcat:
    threads:
      max: 200                  # Platform threads (backup)
    max-connections: 10000      # Max concurrent connections
    accept-count: 500           # Queue when all connections used
    connection-timeout: 5000    # 5s connection timeout

  # Virtual threads handle the actual request processing
  # Each request gets its own virtual thread (lightweight, ~1KB stack)
  # vs platform threads (~1MB stack)
  #
  # Benefit: 10,000+ concurrent requests without thread pool exhaustion
  # Key: Virtual threads park on I/O (FOH calls, Redis, MySQL)
  #       and release the carrier thread automatically
```

### 5.3 Distributed Locking (Redis)

```java
/**
 * Redis-based distributed lock para prevenir double-submit en pagos.
 *
 * Implementación: Redis SETNX con TTL
 * Key pattern: lock:payment:{userId} o lock:pin:{userId}
 * TTL: 30s (suficiente para completar transacción + buffer)
 *
 * Flujo:
 * 1. SETNX lock:payment:user123 = {requestId} EX 30
 * 2. Si OK → proceder con pago
 * 3. Si FAIL → retornar 409 Conflict (o respuesta idempotente si existe)
 * 4. Al completar → DEL lock:payment:user123
 * 5. Si timeout → TTL auto-release (30s)
 */

// Pseudocódigo:
//
// @Component
// public class RedisDistributedLock implements DistributedLockPort {
//
//     private final StringRedisTemplate redis;
//
//     public boolean tryAcquire(String key, long ttlSeconds) {
//         Boolean acquired = redis.opsForValue()
//             .setIfAbsent(key, UUID.randomUUID().toString(),
//                          Duration.ofSeconds(ttlSeconds));
//         return Boolean.TRUE.equals(acquired);
//     }
//
//     public void release(String key) {
//         // Lua script para release atómico (solo si soy el owner)
//         redis.execute(RELEASE_SCRIPT, List.of(key), lockValue);
//     }
// }
```

### 5.4 Rate Limiting Strategy

```yaml
# Rate limiting por nivel (implementado en Apigee + Application level)

# NIVEL 1: Apigee (API Gateway)
apigee:
  rate-limit:
    global:
      requests-per-second: 5000
    per-app:
      requests-per-minute: 1000
    per-user:
      requests-per-minute: 120

# NIVEL 2: Application (Spring)
rate-limit:
  payment:
    per-user:
      max-requests: 5
      window-seconds: 60              # Max 5 pagos/minuto por usuario
    global:
      max-requests: 500
      window-seconds: 1               # Max 500 pagos/segundo global

  pin-change:
    per-user:
      max-requests: 3
      window-seconds: 300             # Max 3 intentos de PIN en 5 min

  cash-advance:
    per-user:
      max-requests: 3
      window-seconds: 60
```

---

## 6. ESTRATEGIA DE MIGRACIÓN (Strangler Fig Pattern)

### 6.1 Overview de Fases

```
Timeline:

Phase 0   Phase 1   Phase 2   Phase 3   Phase 4   Phase 5   Phase 6
Foundation Product  Product   Business  Business  Auth +    Decomm.
Setup     Build    Cutover   Build     Cutover   ext-foh   Legacy

 2 weeks   6 weeks  2 weeks   8 weeks   3 weeks   6 weeks   4 weeks
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼──────┤

Total estimado: ~31 semanas (8 meses)
```

### 6.2 PHASE 0: Foundation Setup (Semanas 1-2)

**Objetivo:** Preparar infraestructura base y herramientas compartidas.

```
Tareas:
┌────────────────────────────────────────────────────────────────┐
│ 0.1 Configurar Observabilidad                                  │
│     ├── Desplegar OpenTelemetry Collector                      │
│     ├── Configurar Prometheus + Grafana                        │
│     ├── Crear dashboards base (latencia, error rate, TPS)      │
│     └── Configurar alertas                                     │
│                                                                │
│ 0.2 Crear proyecto base (archetype Maven)                      │
│     ├── Parent POM con versiones unificadas                    │
│     ├── Módulo shared (DTOs, exceptions, utils)                │
│     ├── Configuración Resilience4j default                     │
│     ├── Interceptors comunes (MDC, headers, metrics)           │
│     └── Test infrastructure (WireMock, Testcontainers)         │
│                                                                │
│ 0.3 Provisionar infraestructura                                │
│     ├── Redis Cluster (6 nodos: 3 master + 3 replica)          │
│     ├── MySQL Read Replica (para Product queries)              │
│     ├── Configurar CI/CD pipelines (Azure DevOps)              │
│     └── Configurar feature flags (LaunchDarkly o similar)      │
│                                                                │
│ 0.4 Crear Anti-Corruption Layer base                           │
│     ├── FohClient abstraction (reemplaza foundation-toh)       │
│     ├── Encryption module unificado                            │
│     ├── Auth token cache module                                │
│     └── Response validator unificado                           │
└────────────────────────────────────────────────────────────────┘
```

**Entregable:** Archetype Maven, infra desplegada, pipelines configurados.

---

### 6.3 PHASE 1: Product Microservice - Build (Semanas 3-8)

**Objetivo:** Construir el Product Microservice completo con tests.

```
Sprint 1 (Semanas 3-4): Core + Catalog + Customer
┌────────────────────────────────────────────────────────────────┐
│ 1.1 Scaffold del proyecto us-product-toh                       │
│     ├── Hexagonal architecture skeleton                        │
│     ├── WebFlux + Netty configuration                          │
│     ├── Redis Cluster connection (reactive)                    │
│     ├── Circuit breaker configuration                          │
│     └── Health checks + actuator                               │
│                                                                │
│ 1.2 Implementar Product Catalog                                │
│     ├── GET /product/v1/catalog                                │
│     ├── FohProductAdapter (migrar lógica de gw-qproducts)      │
│     ├── Multi-level cache (L1+L2)                              │
│     ├── Encryption module (RSA+AES para FOH)                   │
│     ├── Unit tests + Integration tests (WireMock)              │
│     └── Contract tests                                         │
│                                                                │
│ 1.3 Implementar Customer Profile                               │
│     ├── GET /product/v1/customer                               │
│     ├── GET /product/v1/customer/validation                    │
│     ├── FohCustomerAdapter                                     │
│     └── Cache strategy (L2 Redis, TTL: 10min)                  │
└────────────────────────────────────────────────────────────────┘

Sprint 2 (Semanas 5-6): Campaigns + Transactions + Queries
┌────────────────────────────────────────────────────────────────┐
│ 1.4 Implementar Campaigns                                      │
│     ├── GET /product/v1/campaigns                              │
│     ├── GET /product/v1/campaigns/amounts                      │
│     ├── Feature flags por app version (migrar de ux-qry-toh)   │
│     └── Cache L1+L2                                            │
│                                                                │
│ 1.5 Implementar Transaction History                            │
│     ├── GET /product/v1/transactions (paginado)                │
│     ├── FohTransactionAdapter                                  │
│     └── Cache L1 (TTL: 2min)                                   │
│                                                                │
│ 1.6 Implementar Queries adicionales                            │
│     ├── GET /product/v1/quotas                                 │
│     ├── GET /product/v1/installment-plans                      │
│     ├── GET /product/v1/defer                                  │
│     ├── GET /product/v1/maxi-cash                              │
│     ├── GET /product/v1/card-config/check                      │
│     ├── GET /product/v1/banks/{type}                           │
│     ├── GET /product/v1/cards/review                           │
│     ├── GET /product/v1/qualification                          │
│     └── GET /product/v1/payment-detail                         │
└────────────────────────────────────────────────────────────────┘

Sprint 3 (Semanas 7-8): Statements + Savings + Card Details
┌────────────────────────────────────────────────────────────────┐
│ 1.7 Implementar Card Statements (EECC)                         │
│     ├── GET /product/v1/statements/details                     │
│     ├── GET /product/v1/statements/billing-cycles              │
│     ├── GET /product/v1/statements/{id}/consolidated           │
│     ├── GET /product/v1/statements/{id}/groups                 │
│     ├── GET /product/v1/statements/{id}/pdf                    │
│     └── FohStatementAdapter (migrar lógica de gw-qry-eecc)    │
│                                                                │
│ 1.8 Implementar Savings Account (AhorroH)                      │
│     ├── POST /product/v1/savings/balance                       │
│     ├── POST /product/v1/savings/details                       │
│     ├── POST /product/v1/savings/movements                     │
│     ├── FohSavingsAdapter (migrar encrypt/decrypt flow)        │
│     └── Cache L2 (TTL: 2min para balance)                      │
│                                                                │
│ 1.9 Implementar Card Details                                   │
│     ├── POST /product/v1/card/data                             │
│     ├── OTP validation integration                             │
│     ├── Encryption flow (RSA+AES)                              │
│     └── Security: no cachear datos sensibles                   │
│                                                                │
│ 1.10 Load Testing                                              │
│      ├── k6 / Gatling load tests                               │
│      ├── Target: 1000 req/s per endpoint                       │
│      ├── P99 latency < 500ms                                   │
│      └── Verify circuit breakers under load                    │
└────────────────────────────────────────────────────────────────┘
```

---

### 6.4 PHASE 2: Product Microservice - Cutover (Semanas 9-10)

**Objetivo:** Migración gradual del tráfico al Product Microservice.

```
Estrategia: Canary Deployment con Feature Flags
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│  Semana 9: Parallel Run (Shadow Mode)                          │
│  ├── Deploy Product MS en producción                           │
│  ├── Configurar Apigee para mirror traffic (dual-write reads)  │
│  ├── Comparar responses entre legacy y Product MS              │
│  ├── Medir latencia, error rates, response consistency         │
│  └── Fix discrepancias encontradas                             │
│                                                                │
│  Semana 10: Traffic Shifting                                   │
│  ├── Día 1: 5% tráfico → Product MS (canary)                  │
│  ├── Día 2: 25% tráfico (si metrics OK)                       │
│  ├── Día 3: 50% tráfico                                       │
│  ├── Día 4: 75% tráfico                                       │
│  ├── Día 5: 100% tráfico → Product MS                         │
│  ├── Mantener legacy en standby 2 semanas más                  │
│  └── Rollback automático si error_rate > 1%                    │
│                                                                │
│  Post-Cutover (Semana 11-12):                                  │
│  ├── Monitorear estabilidad 2 semanas                          │
│  ├── Descomisionar: ux-qry-toh-apigee-private                 │
│  ├── Descomisionar: ux-qry-toh-eecc-apigee                    │
│  ├── Descomisionar: ux-ahorroh                                 │
│  ├── Descomisionar: ux-details-toh                             │
│  ├── Descomisionar: gw-qry-toh-apigee-private                 │
│  ├── Descomisionar: gw-qry-toh-eecc-apigee                    │
│  ├── Descomisionar: gw-qproducts-toh                           │
│  ├── Descomisionar: gw-qry-ahorroh                             │
│  └── Descomisionar: domain-details-toh                         │
│                                                                │
│  Servicios eliminados: 9 de 19                                 │
│  Servicios restantes: 10                                       │
└────────────────────────────────────────────────────────────────┘
```

**Routing en Apigee durante cutover:**
```xml
<!-- Apigee Proxy Configuration -->
<RouteRule name="product-canary">
  <Condition>
    request.header.X-Canary-Product == "true"
    OR random() < {traffic_percentage}
  </Condition>
  <TargetEndpoint>us-product-toh-service</TargetEndpoint>
</RouteRule>
<RouteRule name="product-legacy">
  <TargetEndpoint>us-ux-qry-toh-apigee-private-service</TargetEndpoint>
</RouteRule>
```

---

### 6.5 PHASE 3: Business Microservice - Build (Semanas 11-18)

**Objetivo:** Construir el Business Microservice con foco en concurrencia y confiabilidad.

```
Sprint 4 (Semanas 11-12): Core + Payments
┌────────────────────────────────────────────────────────────────┐
│ 3.1 Scaffold del proyecto us-business-toh                      │
│     ├── Hexagonal architecture skeleton                        │
│     ├── WebMVC + Virtual Threads                               │
│     ├── MySQL + HikariCP (pool optimizado)                     │
│     ├── Redis (distributed locking)                            │
│     ├── Flyway migrations                                      │
│     ├── GCP PubSub integration                                 │
│     └── Health checks + actuator + tracing                     │
│                                                                │
│ 3.2 Implementar Payment Orchestrator                           │
│     ├── POST /business/v1/payment/ohpay                        │
│     ├── POST /business/v1/payment/ahorramas                    │
│     ├── POST /business/v1/payment/debit/billing                │
│     ├── GET  /business/v1/payment/debit/confirmation/{order}   │
│     ├── GET  /business/v1/payment/details                      │
│     ├── GET  /business/v1/payment/accounts                     │
│     ├── POST /business/v1/payment/validation/next-step         │
│     ├── Idempotency key implementation                         │
│     ├── Distributed lock (Redis SETNX)                         │
│     ├── Transactional outbox for events                        │
│     ├── FOH encryption flow                                    │
│     └── Compensación/rollback para pagos fallidos              │
│                                                                │
│ 3.3 Implementar Transaction Log                                │
│     ├── Audit trail para todas las transacciones               │
│     ├── Flyway: V1__create_business_tables.sql                 │
│     └── Scheduled cleanup de idempotency keys                  │
└────────────────────────────────────────────────────────────────┘

Sprint 5 (Semanas 13-14): Card Operations + Cash
┌────────────────────────────────────────────────────────────────┐
│ 3.4 Implementar Card Operations                                │
│     ├── POST /business/v1/card/config                          │
│     ├── POST /business/v1/card/operation                       │
│     ├── JWT obfuscation (migrar de gw-cmd-toh)                 │
│     └── Domain events: CardConfigChangedEvent                  │
│                                                                │
│ 3.5 Implementar Cash Advance                                   │
│     ├── POST /business/v1/cash-advance                         │
│     ├── POST /business/v1/cash-advance/simulation              │
│     ├── Idempotency + distributed lock                         │
│     └── Max financial protection validation                    │
│                                                                │
│ 3.6 Implementar Cash Credit                                    │
│     ├── POST /business/v1/cash-credit                          │
│     ├── POST /business/v1/cash-credit/simulation               │
│     └── Idempotency + distributed lock                         │
└────────────────────────────────────────────────────────────────┘

Sprint 6 (Semanas 15-16): Installments + Defer + Credit Line
┌────────────────────────────────────────────────────────────────┐
│ 3.7 Implementar Installment Plans                              │
│     ├── POST /business/v1/installment-plan                     │
│     └── Idempotency + distributed lock                         │
│                                                                │
│ 3.8 Implementar Defer/Reschedule                               │
│     ├── POST /business/v1/defer/reschedule                     │
│     └── Idempotency + distributed lock                         │
│                                                                │
│ 3.9 Implementar Credit Line                                    │
│     ├── POST /business/v1/credit-line                          │
│     └── Idempotency + distributed lock                         │
│                                                                │
│ 3.10 Implementar Bank Account + Sending Info                   │
│      ├── POST /business/v1/bank-account/validate               │
│      ├── POST /business/v1/bank-account/detail                 │
│      └── POST /business/v1/sending-info                        │
└────────────────────────────────────────────────────────────────┘

Sprint 7 (Semanas 17-18): PIN + OTP + Auth + Load Tests
┌────────────────────────────────────────────────────────────────┐
│ 3.11 Implementar PIN Management                                │
│      ├── POST /business/v1/pin/change                          │
│      ├── RSA+AES encryption flow                               │
│      ├── Attempt counter (DB-backed)                           │
│      ├── Circuit breaker (migrar de ux-operations-toh)         │
│      └── Domain event: PinChangedEvent                         │
│                                                                │
│ 3.12 Implementar OTP                                           │
│      ├── POST /business/v1/otp/generate                        │
│      └── Integration with us-component-cmd-otp                 │
│                                                                │
│ 3.13 Implementar Sign-In                                       │
│      ├── POST /business/v1/sign-in                             │
│      └── Delegated to gw-auth-foh (token cache)                │
│                                                                │
│ 3.14 Outbox Event Processor                                    │
│      ├── Scheduled job: poll outbox_events table               │
│      ├── Publish to GCP PubSub                                 │
│      ├── Mark as published                                     │
│      ├── Retry with exponential backoff                        │
│      └── Dead letter queue for max_retries exceeded            │
│                                                                │
│ 3.15 Load Testing + Chaos Engineering                          │
│      ├── k6 load tests: target 1000 TPS para payments          │
│      ├── Chaos: kill Redis → verify fallback                   │
│      ├── Chaos: slow FOH → verify circuit breaker              │
│      ├── Chaos: MySQL down → verify graceful degradation       │
│      ├── Verify idempotency under concurrent requests          │
│      └── P99 latency: <1s for payments, <500ms for queries     │
└────────────────────────────────────────────────────────────────┘
```

---

### 6.6 PHASE 4: Business Microservice - Cutover (Semanas 19-21)

```
Estrategia: Blue/Green con Canary por tipo de operación
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│  Semana 19: Shadow Mode + Read Operations                      │
│  ├── Deploy Business MS en producción                          │
│  ├── Shadow: mirror payment requests (no execute)              │
│  ├── Cutover read endpoints first (payment/details, accounts)  │
│  └── Validate response parity                                  │
│                                                                │
│  Semana 20: Gradual Write Cutover                              │
│  ├── Día 1: card/config (bajo riesgo) → 100%                  │
│  ├── Día 2: bank-account, sending-info → 100%                 │
│  ├── Día 3: cash-advance/simulation, cash-credit/simulation   │
│  ├── Día 4: payment/ohpay 5% canary                           │
│  ├── Día 5: payment/ohpay 25%, payment/ahorramas 5%           │
│  ├── Día 6: all payments 50%                                   │
│  ├── Día 7: all payments 100%                                  │
│  └── Rollback: automático si error_rate > 0.5%                 │
│                                                                │
│  Semana 21: Remaining Operations                               │
│  ├── Día 1: installment-plan, defer, credit-line → 100%       │
│  ├── Día 2: pin/change 5% → 25% → 50%                        │
│  ├── Día 3: pin/change 100%, otp → 100%                       │
│  ├── Día 4: sign-in → 100%                                    │
│  └── Día 5: full cutover complete                              │
│                                                                │
│  Post-Cutover:                                                 │
│  ├── Monitorear 2 semanas                                      │
│  ├── Descomisionar: ux-cmd-toh-apigee                          │
│  ├── Descomisionar: ux-payment-toh                             │
│  ├── Descomisionar: ux-operations-toh                          │
│  ├── Descomisionar: gw-cmd-toh-apigee-private                  │
│  ├── Descomisionar: domain-payment-toh                         │
│  └── Descomisionar: domain-operations-toh                      │
│                                                                │
│  Servicios eliminados acumulado: 15 de 19                      │
│  Servicios restantes: 4 (ux-toh, gw-auth-foh, ext-foh,        │
│                          + 2 nuevos: product, business)        │
└────────────────────────────────────────────────────────────────┘
```

---

### 6.7 PHASE 5: Auth Optimization + ext-foh Migration (Semanas 22-27)

```
Sprint 8-9 (Semanas 22-25): ext-foh Modernization
┌────────────────────────────────────────────────────────────────┐
│ 5.1 Migrar ext-foh de Java 8 → Java 21                        │
│     ├── Actualizar Spring Boot 2.3 → 3.5.x                    │
│     ├── Migrar Swagger Codegen → OpenAPI Generator 7.x         │
│     ├── Migrar Retrofit 2.5 → WebClient reactive               │
│     ├── Migrar Jedis 3.0 → Lettuce reactive                   │
│     ├── Migrar tunki-pubsub → spring-cloud-gcp-pubsub          │
│     ├── Migrar Firebase Admin → versión actual                 │
│     ├── Actualizar Jetty → Netty                               │
│     ├── Mantener TODOS los endpoints igual                     │
│     └── Tests de regresión completos                           │
│                                                                │
│ 5.2 Separar ext-foh en Integration Context                     │
│     ├── Extraer CashOut logic → integrar en Business MS        │
│     ├── Mantener notification handlers                         │
│     ├── Limpiar Swagger contracts obsoletos                    │
│     └── Optimizar PubSub handlers                              │
└────────────────────────────────────────────────────────────────┘

Sprint 10 (Semanas 26-27): Auth + ux-toh Optimization
┌────────────────────────────────────────────────────────────────┐
│ 5.3 Optimizar gw-auth-foh                                      │
│     ├── Redis Cluster (vs single instance actual)              │
│     ├── Token pre-warming (background refresh)                 │
│     ├── Circuit breaker refinado                               │
│     ├── Reducir timeouts: 100s → 5s                            │
│     └── Métricas: token cache hit ratio                        │
│                                                                │
│ 5.4 Evaluar ux-toh                                             │
│     ├── Si solo queda como proxy → mover lógica a Product MS   │
│     ├── Migrar MySQL data si necesario                         │
│     ├── Redis cache → integrar en Redis Cluster                │
│     └── Flyway migrations → mover a Business MS si aplica      │
└────────────────────────────────────────────────────────────────┘
```

---

### 6.8 PHASE 6: Decommission Legacy (Semanas 28-31)

```
┌────────────────────────────────────────────────────────────────┐
│ 6.1 Eliminar V0 endpoints (backward compatibility)             │
│     ├── Verificar que ningún cliente usa V0                    │
│     ├── Remover controllers V0 de Business MS                  │
│     └── Actualizar Apigee routing                              │
│                                                                │
│ 6.2 Cleanup de librerías                                       │
│     ├── Unificar foundation-toh → versión única                │
│     ├── Deprecar libs no usadas                                │
│     └── Actualizar tunki-common a versión final                │
│                                                                │
│ 6.3 Descomisionar servicios restantes                          │
│     ├── ux-toh (si lógica migrada)                             │
│     ├── Eliminar repos de Azure DevOps (archivar)              │
│     └── Cleanup Kubernetes deployments                         │
│                                                                │
│ 6.4 Documentación final                                        │
│     ├── Architecture Decision Records (ADRs)                   │
│     ├── Runbooks operativos                                    │
│     ├── API documentation (OpenAPI 3.1)                        │
│     └── Disaster recovery procedures                           │
└────────────────────────────────────────────────────────────────┘
```

---

## 7. ARQUITECTURA FINAL (Post-Migración)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CLIENTE MÓVIL / WEB                            │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
┌────────────────────────────────────▼────────────────────────────────────┐
│                          API GATEWAY (Apigee)                          │
│         Rate Limiting │ Auth │ Routing │ Throttling │ Logging          │
└────────────┬───────────────────────┬───────────────────┬───────────────┘
             │                       │                   │
    ┌────────▼────────┐    ┌─────────▼──────┐  ┌────────▼────────┐
    │  PRODUCT MS     │    │  BUSINESS MS   │  │  AUTH SERVICE   │
    │  (WebFlux)      │    │  (WebMVC +     │  │  (gw-auth-foh   │
    │                 │    │   VThreads)    │  │   optimizado)   │
    │  • Catalog      │    │               │  │                 │
    │  • Statements   │    │  • Payments    │  │  • Token mgmt   │
    │  • Campaigns    │    │  • Card ops    │  │  • OTP           │
    │  • Card details │    │  • Cash adv    │  │  • Session       │
    │  • Savings      │    │  • PIN mgmt    │  │                 │
    │  • Transactions │    │  • Credit line │  │                 │
    │  • Customer     │    │  • Installment │  │                 │
    └───────┬─────────┘    └──────┬────────┘  └────────┬────────┘
            │                     │                     │
    ┌───────▼─────────────────────▼─────────────────────▼────────┐
    │                    REDIS CLUSTER                            │
    │   L2 Cache │ Distributed Locks │ Token Cache │ Sessions    │
    └────────────────────────────────────────────────────────────┘
            │                     │
    ┌───────▼──────┐    ┌────────▼────────┐
    │ FOH Adapter  │    │    MySQL        │
    │ (ACL Layer)  │    │  (Business DB)  │
    │              │    │                 │
    │ Encryption   │    │ • Idempotency   │
    │ Validation   │    │ • Transaction   │
    │ Retry        │    │   Log           │
    │ CB           │    │ • Outbox Events │
    └──────┬───────┘    │ • PIN Attempts  │
           │            └─────────────────┘
    ┌──────▼───────┐          │
    │ FOH Core     │    ┌─────▼────────────┐
    │ Banking      │    │  GCP PubSub      │
    │ (External)   │    │  Event Bus       │
    └──────────────┘    └─────┬────────────┘
                              │
                       ┌──────▼───────┐
                       │ Integration  │
                       │ Service      │
                       │ (ex ext-foh) │
                       │ Java 21      │
                       └──────────────┘

Servicios finales: 4 (vs 19 actuales)
─────────────────────────────────────
1. us-product-toh      (nuevo)
2. us-business-toh     (nuevo)
3. us-auth-toh         (optimizado de gw-auth-foh)
4. us-integration-toh  (migrado de ext-foh)
```

---

## 8. COMPARATIVA AS-IS vs TO-BE

```
Métrica                  │ AS-IS (Actual)     │ TO-BE (Target)
─────────────────────────┼────────────────────┼──────────────────
Servicios                │ 19 microservicios  │ 4 microservicios
Java version             │ 8 + 21 (mixed)     │ 21 (unified)
Spring Boot              │ 2.3 + 3.4-3.5      │ 3.5.x (unified)
HTTP Client              │ 3 variantes        │ 1 (WebClient/unified)
Circuit Breakers         │ 1 de 19 servicios  │ 4 de 4 servicios
Timeouts FOH             │ 100 segundos       │ 5-15 segundos
MySQL Pool               │ max=10 conexiones  │ max=50 (tuneado)
Redis                    │ Single instances    │ Redis Cluster (6 nodes)
Idempotency              │ No existe          │ Sí (DB-backed, 24h TTL)
Distributed Locks        │ Solo ext-foh       │ Todos los writes
Rate Limiting            │ No existe          │ Por usuario + endpoint
Event Publishing         │ Sólo PubSub        │ Outbox + PubSub
Tracing                  │ MDC manual         │ OpenTelemetry distributed
Cache Strategy           │ Single-level       │ L1 (Caffeine) + L2 (Redis)
Encryption libs          │ 4 variantes        │ 1 módulo unificado
Duplicate Payment Logic  │ 2 servicios        │ 1 Payment Orchestrator
Load Testing             │ No existe          │ k6 automatizado en CI
P99 Latency (payments)   │ ~5-10s estimado    │ <1s target
P99 Latency (queries)    │ ~2-5s estimado     │ <500ms target
Max TPS (estimated)      │ ~100-200           │ >1000 target
```

---

## 9. RIESGOS Y MITIGACIÓN

| # | Riesgo | Impacto | Probabilidad | Mitigación |
|---|--------|---------|-------------|------------|
| 1 | FOH Core Bank no soporta mayor concurrencia | Alto | Media | Bulkhead pattern para limitar llamadas concurrentes a FOH. Negociar con FOH rate limits. |
| 2 | Inconsistencia de datos durante cutover | Alto | Baja | Shadow mode + response comparison antes de cutover. Rollback automático. |
| 3 | Encryption flow breaks en migración | Alto | Media | Tests con payloads reales de FOH. WireMock con responses encriptadas. |
| 4 | ext-foh migration (Java 8→21) rompe contratos | Alto | Alta | Consumer-driven contract tests. Migration incremental (Spring Boot 2.3→2.7→3.x). |
| 5 | Redis Cluster failover afecta pagos | Alto | Baja | Fallback a FOH directo (sin cache). Distributed lock con TTL auto-release. |
| 6 | Team learning curve (WebFlux, Hexagonal) | Medio | Alta | Workshops previos. Product MS primero (read-only, menor riesgo). |
| 7 | Apigee routing errors durante canary | Medio | Media | Feature flags además de routing. Kill switch por servicio. |
| 8 | Performance regression en nueva arquitectura | Medio | Baja | Load tests en cada sprint. Benchmark antes/después de cutover. |

---

## 10. DECISIONES ARQUITECTÓNICAS (ADRs)

### ADR-001: WebFlux para Product, WebMVC para Business
- **Decisión:** Product usa WebFlux (reactive), Business usa WebMVC + Virtual Threads
- **Razón:** Product es read-heavy → se beneficia de non-blocking I/O. Business necesita transacciones ACID → WebMVC es más simple y compatible con JPA/@Transactional. Virtual Threads dan concurrencia equivalente sin la complejidad reactiva.

### ADR-002: Hexagonal Architecture en ambos servicios
- **Decisión:** Ports & Adapters para separar dominio de infraestructura
- **Razón:** Facilita testing (mock ports), permite cambiar FOH adapter sin tocar lógica de negocio, y prepara para potencial cambio de Core Bank.

### ADR-003: Transactional Outbox para eventos
- **Decisión:** Outbox table + scheduled poller en vez de publish directo a PubSub
- **Razón:** Garantiza at-least-once delivery atómico con la transacción de negocio. Evita inconsistencia entre DB commit y event publish.

### ADR-004: Idempotency Key obligatorio en writes
- **Decisión:** Header X-Idempotency-Key requerido en todos los POST transaccionales
- **Razón:** Previene double-charging en pagos por retry de red, timeout, etc. Patrón estándar en fintech (Stripe, MercadoPago).

### ADR-005: Migración ext-foh como último paso
- **Decisión:** ext-foh se migra al final (Phase 5)
- **Razón:** Es el servicio más complejo (11+ integraciones, PubSub, Firebase, Swagger codegen). Migrarlo primero tiene alto riesgo. Los servicios nuevos pueden convivir con ext-foh legacy temporalmente.

### ADR-006: No migrar gw-auth-foh, solo optimizar
- **Decisión:** Auth service se optimiza, no se reescribe
- **Razón:** Funciona correctamente, solo necesita Redis Cluster, mejores timeouts y circuit breaker. El ROI de reescribirlo es bajo.
