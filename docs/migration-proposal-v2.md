# Propuesta de Migracion Arquitectonica — Tunki TOH v2
## Microservicios SRP · MongoDB · Spring Boot 4.0 · Alta Concurrencia Netflix-like

**Fecha:** 2026-03-02 | **Version:** 2.0
**Referencia:** Patrones de Netflix OSS, Spotify Backstage, Mercado Libre Platform

> **NOTA (2026-03-12):** Este documento es la propuesta v2 (19→7 MS) — se conserva como **referencia tecnica** para schemas MongoDB, patron Outbox y propuestas de reactividad. La propuesta vigente es **v3.4 (18→15 MS)**: [`migration-proposal-v3.md`](migration-proposal-v3.md).

---

## 1. CAMBIOS RESPECTO A v1

| # | Cambio | v1 | v2 |
|---|--------|----|----|
| 1 | **Conexión Core Bank** | A través de ext-foh (legacy) | Directa desde cada MS, ext-foh eliminado |
| 2 | **Base de datos** | MySQL relacional | **MongoDB** (document store) |
| 3 | **Agrupación de servicios** | 2 macroservicios (Product + Business) | **7 microservicios SRP** por dominio |
| 4 | **Timeouts** | Global por servicio | **Per-endpoint** configurable |
| 5 | **Auth Service** | Servicio independiente | **Embebido como módulo compartido** (library) |
| 6 | **Reactividad** | WebFlux (Product) + VThreads (Business) | **2 propuestas homogéneas** (A: full WebFlux, B: full VThreads) |
| 7 | **Framework** | Spring Boot 3.5.x + Java 21 | **Spring Boot 4.0 + Java 25 LTS** |
| 8 | **Outbox Events** | MySQL outbox table | **MongoDB Change Streams** |

---

## 2. HALLAZGO CLAVE: ext-foh NO ES UN PROXY A FOH

El análisis profundo de `us-ext-foh` reveló que **no conecta al FOH Core Bank directamente**. En realidad es un orquestador que conecta a **9 microservicios internos** del ecosistema Tunki:

```mermaid
graph TB
    subgraph "Lo que creíamos (v1)"
        EXT1["ext-foh"] -->|"directo"| FOH1["FOH Core Bank"]
    end

    subgraph "Lo que realmente hace ext-foh"
        EXT2["ext-foh<br/>(Orquestador)"]
        EXT2 --> CUST["us-core-customer-service"]
        EXT2 --> USER["us-core-user-service"]
        EXT2 --> ACC["us-core-account-service"]
        EXT2 --> CARD["us-core-card-service"]
        EXT2 --> OPS["us-core-operation-service"]
        EXT2 --> WORK["us-core-worker-service"]
        EXT2 --> COMM["us-core-commerce-service"]
        EXT2 --> NOTIF["us-component-notification-service"]
        EXT2 --> CACHE["us-component-cache-service"]
        EXT2 --> PROF["us-ux-customer-profile-service"]
        EXT2 --> PS["GCP PubSub<br/>(7 topics)"]
    end

    style EXT1 fill:#ff6b6b,stroke:#c92a2a,color:#fff
    style EXT2 fill:#ff6b6b,stroke:#c92a2a,color:#fff
    style FOH1 fill:#748ffc,stroke:#4c6ef5,color:#fff
```

**Implicación:** Los nuevos microservicios deben conectarse **directamente a estos 9 core services**, absorbiendo la lógica de orquestación de ext-foh. No existe un único "FOH Core Bank endpoint" — son múltiples servicios internos.

---

## 3. STACK TECNOLÓGICO v2

```mermaid
graph LR
    subgraph "Runtime"
        JAVA["Java 25 LTS"]
        SB["Spring Boot 4.0.x<br/>(Spring Framework 7)"]
        JEE["Jakarta EE 11"]
    end

    subgraph "Propuesta A: WebFlux"
        WF["Spring WebFlux<br/>+ Netty"]
        R2["Reactive Streams<br/>Project Reactor"]
    end

    subgraph "Propuesta B: Virtual Threads"
        VT["Spring WebMVC<br/>+ Virtual Threads"]
        TH["java.lang.Thread.ofVirtual()"]
    end

    subgraph "Data"
        MONGO["MongoDB 7.x<br/>(Replica Set)"]
        REDIS["Redis Cluster 7.x<br/>(6 nodos)"]
    end

    subgraph "Messaging"
        PUBSUB["GCP Pub/Sub<br/>(Event Bus)"]
    end

    subgraph "Resilience"
        R4J["Resilience4j 2.x<br/>CB + Bulkhead + Retry<br/>+ TimeLimiter"]
    end

    JAVA --> SB --> JEE
    SB --> WF
    SB --> VT

    style JAVA fill:#f59f00,stroke:#e67700,color:#fff
    style SB fill:#51cf66,stroke:#2f9e44,color:#fff
    style MONGO fill:#00684a,stroke:#004d40,color:#fff
    style REDIS fill:#ff6b6b,stroke:#e03131,color:#fff
```

### ¿Por qué Spring Boot 4.0?

| Feature | Beneficio para Tunki TOH |
|---------|--------------------------|
| **Java 25 LTS support** | Virtual Threads mejorados, Scoped Values, Structured Concurrency |
| **Spring Framework 7** | HTTP Service Clients nativos (reemplaza Retrofit/foundation-toh), API Versioning built-in |
| **Jakarta EE 11** | Alineación con estándares enterprise actuales |
| **JSpecify null safety** | Prevención de NPE a nivel de compilación |
| **Modular jars** | Menor footprint de memoria por microservicio |
| **GraalVM Native** | Startup <1s para servicios stateless (futuro) |

### ¿Por qué MongoDB sobre MySQL?

| Criterio | MySQL (v1) | MongoDB (v2) | Justificación |
|----------|-----------|-------------|---------------|
| **Schema** | Rígido, requiere Flyway | Flexible, schemaless | Los DTOs de FOH cambian frecuentemente; MongoDB adapta sin migrations |
| **Concurrencia escritura** | Row-level locking | Document-level locking, lock-free reads | Mejor para pagos concurrentes |
| **Horizontal scaling** | Read replicas (limitado) | Sharding nativo | Escala horizontalmente con el tráfico |
| **Outbox pattern** | Polling scheduled job | **Change Streams** (push-based, real-time) | Latencia de evento de segundos → milisegundos |
| **Transaction log** | Relational JOIN | Embedded documents | Log de pago + detalles en un solo documento |
| **TTL indexes** | Manual cleanup | TTL index nativo | Idempotency keys auto-expire sin cron job |
| **Aggregation** | SQL complejos | Aggregation Pipeline | Analytics de transacciones en real-time |
| **Reference** | Netflix, Uber, eBay | Usan MongoDB para transacciones de alto volumen |

---

## 4. MICROSERVICIOS SRP — DESCOMPOSICIÓN POR DOMINIO

### 4.1 Principio de diseño

En lugar de 2 macroservicios (Product + Business), aplicamos **Single Responsibility Principle** mapeando a los bounded contexts reales del negocio. Cada microservicio:
- Tiene **una única razón para cambiar**
- Se despliega y escala **independientemente**
- Tiene su **propia colección en MongoDB** (database-per-service)
- Mapea a **repos existentes** para facilitar la migración

### 4.2 Los 7 Microservicios

```mermaid
graph TB
    APP["📱 App / Web"] --> APIGEE["Apigee<br/>Rate Limiting · Routing"]

    APIGEE --> MS1 & MS2 & MS3 & MS4 & MS5 & MS6 & MS7

    subgraph "Microservicios Tunki TOH v2"
        MS1["🟢 toh-product-ms<br/>Catálogo · Campañas<br/>Calificación"]
        MS2["🔵 toh-payment-ms<br/>Pagos OhPay · Ahorramas<br/>Débito · Validación"]
        MS3["🟣 toh-account-ms<br/>EECC · Movimientos<br/>AhorroH · Balance"]
        MS4["🟠 toh-card-ms<br/>Datos tarjeta · Config<br/>Bloqueo · Activación"]
        MS5["🔴 toh-credit-ms<br/>Avance efectivo · MaxiCash<br/>Línea crédito · Cuotas"]
        MS6["🟡 toh-security-ms<br/>PIN · OTP · Auth tokens<br/>Sign-in"]
        MS7["⚪ toh-notification-ms<br/>Eventos · CashOut<br/>Email · Interoperabilidad"]
    end

    subgraph "Core Services (downstream existentes)"
        CS1["us-core-customer"]
        CS2["us-core-account"]
        CS3["us-core-operation"]
        CS4["us-core-user"]
        CS5["us-core-worker"]
        CS6["us-core-commerce"]
        CS7["us-component-notification"]
        CS8["us-component-cache"]
    end

    subgraph "Infraestructura Compartida"
        MONGO[("MongoDB<br/>Replica Set")]
        REDIS[("Redis Cluster")]
        PUBSUB["GCP Pub/Sub"]
    end

    MS1 & MS2 & MS3 & MS4 & MS5 & MS6 --> CS1 & CS2
    MS2 & MS5 --> CS3
    MS6 --> CS4
    MS7 --> CS5 & CS6 & CS7
    MS1 & MS4 & MS6 --> CS8

    MS1 & MS2 & MS3 & MS4 & MS5 & MS6 --> MONGO
    MS1 & MS2 & MS3 & MS4 & MS5 & MS6 --> REDIS
    MS2 & MS5 & MS7 --> PUBSUB

    style MS1 fill:#51cf66,stroke:#2f9e44,color:#fff
    style MS2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style MS3 fill:#b197fc,stroke:#7950f2,color:#fff
    style MS4 fill:#ff922b,stroke:#e8590c,color:#fff
    style MS5 fill:#ff6b6b,stroke:#e03131,color:#fff
    style MS6 fill:#fcc419,stroke:#f59f00
    style MS7 fill:#dee2e6,stroke:#868e96
```

### 4.3 Detalle de cada Microservicio

---

#### MS1: `toh-product-ms` — Catálogo y Campañas

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Catálogo de productos, campañas, calificación del cliente, bancos |
| **Naturaleza** | Read-heavy, alta cacheabilidad |
| **Reemplaza** | `ux-toh`, `gw-qproducts-toh`, queries de `ux-qry-toh` (campaigns, qualification, banks) |
| **MongoDB Collection** | `toh_products` |

**Endpoints:**
```yaml
GET  /api/v1/products/catalog              # Catálogo de productos del usuario
GET  /api/v1/products/campaigns            # Campañas disponibles
GET  /api/v1/products/campaigns/amounts    # Montos de campaña
GET  /api/v1/products/qualification        # Calificación del cliente
GET  /api/v1/products/banks/{type}         # Lista de bancos por tipo
```

**Downstream:** `us-core-customer-service`, `us-component-cache-service`, FOH APIs

**Cache strategy:**
- Products catalog: Redis TTL 60min + Caffeine 10min
- Banks list: Redis TTL 24h (dato estático)
- Campaigns: Redis TTL 30min + Caffeine 5min

---

#### MS2: `toh-payment-ms` — Pagos

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Toda la lógica de pagos: OhPay, Ahorramas, Débito, validación de métodos de pago |
| **Naturaleza** | Write-heavy, transaccional, requiere idempotency |
| **Reemplaza** | `ux-cmd-toh` (pagos), `ux-payment-toh`, `gw-cmd-toh` (pagos), `domain-payment-toh` |
| **MongoDB Collections** | `payment_transactions`, `idempotency_keys`, `outbox_events` |

**Endpoints:**
```yaml
POST /api/v1/payments/ohpay                 # Pago OhPay (idempotent)
POST /api/v1/payments/ahorramas             # Pago Ahorramas (idempotent)
POST /api/v1/payments/debit/billing         # Facturación débito (idempotent)
GET  /api/v1/payments/debit/confirmation/{orderNumber}  # Confirmación débito
GET  /api/v1/payments/details               # Detalles de pago
GET  /api/v1/payments/accounts              # Métodos de pago disponibles
POST /api/v1/payments/validation/next-step  # Validar siguiente paso
```

**Patrones de concurrencia:**
- **Idempotency Key** (header `X-Idempotency-Key`, TTL index MongoDB 24h)
- **Distributed Lock** (Redis SETNX, TTL 30s, key: `lock:payment:{userId}`)
- **Outbox** via MongoDB Change Streams → PubSub

**Downstream:** `us-core-account-service`, `us-core-operation-service`, FOH payment APIs, AhorramasService, OhPayService

---

#### MS3: `toh-account-ms` — Cuenta y Movimientos

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Estados de cuenta (EECC), movimientos, AhorroH, balance, cuotas |
| **Naturaleza** | Read-heavy con datos financieros sensibles |
| **Reemplaza** | `ux-qry-toh-eecc`, `gw-qry-toh-eecc`, `ux-ahorroh`, `gw-qry-ahorroh`, queries de `ux-qry-toh` (transactions, quota, payment-detail, installment-plans, defer) |
| **MongoDB Collection** | `account_cache` (cache de consultas) |

**Endpoints:**
```yaml
# --- Estado de Cuenta (EECC) ---
GET  /api/v1/account/statements/details             # Vista general EECC
GET  /api/v1/account/statements/billing-cycles       # Ciclos de facturación
GET  /api/v1/account/statements/{id}/consolidated    # Detalle consolidado
GET  /api/v1/account/statements/{id}/groups          # Detalle por grupo
GET  /api/v1/account/statements/{id}/pdf             # Link al PDF

# --- Movimientos ---
GET  /api/v1/account/transactions                    # Historial de movimientos

# --- AhorroH ---
POST /api/v1/account/savings/balance                 # Balance AhorroH
POST /api/v1/account/savings/details                 # Detalles AhorroH
POST /api/v1/account/savings/movements               # Movimientos AhorroH

# --- Cuotas y Diferidos ---
GET  /api/v1/account/quotas                          # Info de cuotas
GET  /api/v1/account/installment-plans               # Planes de cuotas
GET  /api/v1/account/defer                           # Opciones de diferido
GET  /api/v1/account/payment-detail                  # Detalle de pago
GET  /api/v1/account/maxi-cash                       # Opciones MaxiCash
```

**Downstream:** `us-core-account-service`, `us-core-operation-service`, FOH EECC/Ahorroh APIs

---

#### MS4: `toh-card-ms` — Tarjeta

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Datos de tarjeta (encriptados), configuración, bloqueo, activación, review |
| **Naturaleza** | Mixto: read para datos, write para configuración. Datos sensibles (RSA+AES). |
| **Reemplaza** | `ux-details-toh`, `domain-details-toh`, config de `ux-cmd-toh`, `gw-cmd-toh` (config, operation) |
| **MongoDB Collection** | `card_operations_log` |

**Endpoints:**
```yaml
# --- Datos de Tarjeta ---
POST /api/v1/card/data                    # Obtener datos (encriptados, requiere OTP)

# --- Configuración ---
POST /api/v1/card/config                  # Configurar tarjeta (internet, extranjero, etc.)
POST /api/v1/card/operation               # Operación sobre tarjeta (bloqueo, activación)

# --- Review ---
GET  /api/v1/card/review                  # Lista de tarjetas para review
GET  /api/v1/card/config/check            # Verificar configuración actual

# --- Cliente ---
GET  /api/v1/card/customer                # Info del cliente
GET  /api/v1/card/customer/validation     # Validación del cliente
```

**Seguridad:** RSA+AES encryption obligatorio, OTP pre-validation, datos de tarjeta NUNCA cacheados

---

#### MS5: `toh-credit-ms` — Crédito y Desembolsos

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Avance de efectivo, crédito efectivo (Disef/MaxiCash), línea de crédito, pase a cuotas, reprogramación |
| **Naturaleza** | Write-heavy, transaccional, requiere idempotency |
| **Reemplaza** | `gw-cmd-toh` (cash-advance, cash-credit, credit-line, installment-plan, defer/reschedule, bank-account, sending-info) |
| **MongoDB Collections** | `credit_transactions`, `idempotency_keys`, `outbox_events` |

**Endpoints:**
```yaml
# --- Avance de Efectivo ---
POST /api/v1/credit/cash-advance                 # Solicitar avance (idempotent)
POST /api/v1/credit/cash-advance/simulation      # Simulación

# --- Crédito Efectivo (Disef/MaxiCash) ---
POST /api/v1/credit/cash-credit                  # Solicitar crédito (idempotent)
POST /api/v1/credit/cash-credit/simulation       # Simulación
GET  /api/v1/credit/cash-credit/campaign         # Campañas de crédito
GET  /api/v1/credit/cash-credit/validation       # Validación

# --- Línea de Crédito ---
POST /api/v1/credit/credit-line                  # Incremento de línea (idempotent)

# --- Pase a Cuotas ---
POST /api/v1/credit/installment-plan             # Crear plan de cuotas (idempotent)

# --- Diferidos ---
POST /api/v1/credit/defer/reschedule             # Reprogramar (idempotent)

# --- Cuenta Bancaria ---
POST /api/v1/credit/bank-account/validate        # Validar cuenta
POST /api/v1/credit/bank-account/detail          # Detalle de cuenta

# --- Envío de Información ---
POST /api/v1/credit/sending-info                 # Envío de información
```

**Patrones:** Idempotency + Distributed Lock + Outbox (como payment-ms)

---

#### MS6: `toh-security-ms` — Seguridad y Autenticación

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Cambio de PIN, OTP, tokens de autenticación FOH, sign-in |
| **Naturaleza** | Write (PIN/OTP) + Read (tokens). Cross-cutting pero con lógica de negocio propia. |
| **Reemplaza** | `ux-operations-toh`, `domain-operations-toh`, `gw-auth-foh`, sign-in de `ux-cmd-toh` |
| **MongoDB Collections** | `pin_attempts`, `otp_sessions`, `auth_tokens` |

**Endpoints:**
```yaml
# --- PIN ---
POST /api/v1/security/pin/change              # Cambio de PIN (encriptado)

# --- OTP ---
POST /api/v1/security/otp/generate            # Generar OTP
POST /api/v1/security/otp/validate            # Validar OTP

# --- Auth Tokens ---
POST /api/v1/security/auth/token              # Obtener token FOH
POST /api/v1/security/auth/token/user         # Token por user ID
POST /api/v1/security/auth/token/public       # Token público

# --- Sign In ---
POST /api/v1/security/sign-in                 # Autenticación del usuario
```

**¿Por qué acoplar Auth aquí y no como librería?**

Análisis del `gw-auth-foh` actual:

| Aspecto | Como Librería | Como MS (toh-security-ms) |
|---------|--------------|--------------------------|
| **Tiene endpoints REST propios** | No aplica | ✅ Sí: `/auth-foh`, `/otp/send` |
| **Tiene state propio (Redis)** | Complica embedding | ✅ Maneja su propio cache |
| **Comparte dominio con PIN/OTP** | No | ✅ Seguridad es un bounded context |
| **Si falla, afecta todo** | Falla silenciosa difícil de debuggear | ✅ Circuit Breaker + fallback visible |
| **Escalabilidad independiente** | No puede escalar | ✅ Auto-scaling independiente |

**Decisión:** Auth se **mantiene como microservicio** pero se **fusiona con PIN y OTP** en un único bounded context de **Seguridad**. La razón: tiene endpoints REST, state propio, y lógica de negocio (token rotation, attempt counting). Convertirlo en librería acoplaría estos concerns a todos los consumidores.

**Módulo compartido (library):** Se extrae una **librería liviana `toh-auth-client`** que los otros 6 MS usan para obtener tokens:

```java
// toh-auth-client (shared library, ~5 classes)
public interface AuthTokenClient {
    Mono<String> getToken(String userId);        // WebFlux variant
    String getTokenBlocking(String userId);      // VThread variant
}
// Implementación: HTTP call a toh-security-ms + Redis local cache (TTL: 250s)
```

---

#### MS7: `toh-notification-ms` — Notificaciones y Eventos

| Atributo | Valor |
|----------|-------|
| **Responsabilidad** | Procesamiento de eventos, notificaciones de cashout, email, interoperabilidad. Absorbe la lógica de ext-foh. |
| **Naturaleza** | Event-driven, async, consumer de PubSub |
| **Reemplaza** | `us-ext-foh` (toda su funcionalidad) |
| **MongoDB Collections** | `notification_log`, `cashout_confirmations` |

**Endpoints (REST — para callbacks externos):**
```yaml
# --- User Data (legacy compatibility from ext-foh) ---
GET  /api/v1/notifications/financial-user     # Datos usuario financiero
PUT  /api/v1/notifications/user-email         # Actualizar email
PUT  /api/v1/notifications/user-phone         # Actualizar teléfono
GET  /api/v1/notifications/data-user          # Datos usuario por teléfono

# --- CashOut ---
PUT  /api/v1/notifications/disbursements      # Actualizar estado desembolsos
GET  /api/v1/notifications/processor/data-user # Datos procesador

# --- Transaction Notifications (from FOH) ---
POST /api/v1/notifications/transaction         # Notificar transacción completada
POST /api/v1/notifications/interop-transaction # Transacción interoperabilidad
```

**PubSub Subscriptions (consume):**
- Payment events → procesar notificaciones
- Credit events → procesar desembolsos

**PubSub Publishing:**
- `incorporate-started-publish`
- `savings-operation-completed-publish`
- `savings-operation-failed-publish`
- `interoperability-cce-transfer-completed-publish`
- `interoperability-cce-transfer-completed-v2-publish`
- `interoperability-cce-update-phone-publish`

**Conexiones directas a core services (absorbe de ext-foh):**
- `us-core-customer-service` (CRUD customer)
- `us-core-user-service` (CRUD user)
- `us-core-account-service` (query accounts)
- `us-core-operation-service` (update operations)
- `us-core-worker-service` (query workers)
- `us-core-commerce-service` (query commerce)
- `us-component-notification-service` (send email)
- `us-component-cache-service` (user data cache)

---

### 4.4 Mapping Completo: Repos Actuales → Nuevos Microservicios

```mermaid
graph LR
    subgraph "19 Repos Actuales"
        R1["ux-toh"]
        R2["gw-qproducts"]
        R3["ux-qry-toh<br/>(campaigns, banks,<br/>qualification)"]
        R4["ux-cmd-toh<br/>(pagos)"]
        R5["ux-payment-toh"]
        R6["gw-cmd-toh<br/>(pagos)"]
        R7["domain-payment-toh"]
        R8["ux-qry-toh-eecc"]
        R9["gw-qry-toh-eecc"]
        R10["ux-ahorroh"]
        R11["gw-qry-ahorroh"]
        R12["ux-qry-toh<br/>(transactions, quota,<br/>defer, maxi-cash)"]
        R13["ux-details-toh"]
        R14["domain-details-toh"]
        R15["ux-cmd-toh<br/>(config, operation)"]
        R16["gw-cmd-toh<br/>(cash-adv, credit,<br/>installment, credit-line)"]
        R17["ux-operations-toh"]
        R18["domain-operations-toh"]
        R19["gw-auth-foh"]
        R20["ux-cmd-toh<br/>(sign-in, otp)"]
        R21["ext-foh"]
    end

    subgraph "7 Nuevos Microservicios"
        N1["🟢 toh-product-ms"]
        N2["🔵 toh-payment-ms"]
        N3["🟣 toh-account-ms"]
        N4["🟠 toh-card-ms"]
        N5["🔴 toh-credit-ms"]
        N6["🟡 toh-security-ms"]
        N7["⚪ toh-notification-ms"]
    end

    R1 & R2 & R3 --> N1
    R4 & R5 & R6 & R7 --> N2
    R8 & R9 & R10 & R11 & R12 --> N3
    R13 & R14 & R15 --> N4
    R16 --> N5
    R17 & R18 & R19 & R20 --> N6
    R21 --> N7

    style N1 fill:#51cf66,stroke:#2f9e44,color:#fff
    style N2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style N3 fill:#b197fc,stroke:#7950f2,color:#fff
    style N4 fill:#ff922b,stroke:#e8590c,color:#fff
    style N5 fill:#ff6b6b,stroke:#e03131,color:#fff
    style N6 fill:#fcc419,stroke:#f59f00
    style N7 fill:#dee2e6,stroke:#868e96
```

---

## 5. TIMEOUTS PER-ENDPOINT

### 5.1 Diseño: Anotación `@Timeout` a nivel Controller

En lugar de un timeout global, cada endpoint define su propio timeout basado en la complejidad de la operación downstream:

```java
/**
 * Custom annotation for per-endpoint timeout configuration.
 * Works with Resilience4j TimeLimiter under the hood.
 *
 * Usage:
 *   @EndpointTimeout(duration = "5s", circuitBreaker = "foh-payments")
 *   @PostMapping("/ohpay")
 *   public PaymentResult processOhpay(@RequestBody PaymentRequest req) { ... }
 */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface EndpointTimeout {
    String duration();                    // ISO-8601 duration: "5s", "10s", "15s"
    String circuitBreaker() default "";   // CB instance name
    String bulkhead() default "";         // Bulkhead instance name
    int maxRetries() default 0;          // Max retry attempts (0 = no retry)
    String retryDelay() default "500ms"; // Delay between retries
}
```

### 5.2 Timeouts por Tipo de Operación

```mermaid
graph TD
    subgraph "Tier 1: Ultra-Fast (≤3s)"
        T1A["GET /products/catalog<br/>🕐 3s | Cache L1+L2"]
        T1B["GET /products/banks<br/>🕐 2s | Cache L1 24h"]
        T1C["GET /card/config/check<br/>🕐 3s | Cache L2"]
        T1D["POST /security/auth/token<br/>🕐 3s | Redis cache"]
    end

    subgraph "Tier 2: Fast (≤5s)"
        T2A["GET /account/transactions<br/>🕐 5s | Cache L1 2min"]
        T2B["GET /products/campaigns<br/>🕐 5s | Cache L1+L2"]
        T2C["GET /card/customer<br/>🕐 5s | Cache L2"]
        T2D["POST /security/otp/generate<br/>🕐 5s"]
    end

    subgraph "Tier 3: Standard (≤10s)"
        T3A["POST /payments/ohpay<br/>🕐 10s | Transactional"]
        T3B["POST /payments/ahorramas<br/>🕐 10s | Transactional"]
        T3C["POST /credit/cash-advance<br/>🕐 10s | Transactional"]
        T3D["POST /card/config<br/>🕐 8s"]
        T3E["POST /security/pin/change<br/>🕐 8s | Encrypted"]
    end

    subgraph "Tier 4: Extended (≤15s)"
        T4A["GET /account/statements/{id}/pdf<br/>🕐 15s | PDF generation"]
        T4B["POST /credit/cash-credit<br/>🕐 12s | Multi-step"]
        T4C["POST /credit/credit-line<br/>🕐 12s | Approval flow"]
    end

    style T1A fill:#d3f9d8,stroke:#2f9e44
    style T1B fill:#d3f9d8,stroke:#2f9e44
    style T1C fill:#d3f9d8,stroke:#2f9e44
    style T1D fill:#d3f9d8,stroke:#2f9e44
    style T3A fill:#d0ebff,stroke:#1c7ed6
    style T3B fill:#d0ebff,stroke:#1c7ed6
    style T4A fill:#fff3bf,stroke:#f59f00
```

### 5.3 Configuración YAML per-endpoint

```yaml
# application.yml — Ejemplo para toh-payment-ms
toh:
  timeout:
    endpoints:
      # Tier 1: Cache-backed reads
      "GET /api/v1/payments/accounts":
        duration: 3s
        circuit-breaker: foh-payment-read
        max-retries: 2
        retry-delay: 300ms

      # Tier 2: Direct reads
      "GET /api/v1/payments/details":
        duration: 5s
        circuit-breaker: foh-payment-read
        max-retries: 1

      # Tier 3: Transactional writes
      "POST /api/v1/payments/ohpay":
        duration: 10s
        circuit-breaker: foh-payment-write
        bulkhead: foh-payment-bulkhead
        max-retries: 0  # NEVER retry payments

      "POST /api/v1/payments/ahorramas":
        duration: 10s
        circuit-breaker: foh-payment-write
        bulkhead: foh-payment-bulkhead
        max-retries: 0

      "POST /api/v1/payments/debit/billing":
        duration: 10s
        circuit-breaker: foh-payment-write
        max-retries: 0

    # Default fallback
    default:
      duration: 5s
      circuit-breaker: foh-default
      max-retries: 1
      retry-delay: 500ms
```

---

## 6. MONGODB + OUTBOX PATTERN CON CHANGE STREAMS

### 6.1 Schema de MongoDB (por microservicio)

```javascript
// ═══ toh-payment-ms: Database "toh_payment" ═══

// Collection: payment_transactions
{
  _id: ObjectId,
  transactionId: "txn-uuid-123",           // Unique index
  userId: "user-456",                       // Index
  method: "OHPAY",                          // enum: OHPAY, AHORRAMAS, DEBIT
  amount: NumberDecimal("150.00"),
  currency: "PEN",
  status: "COMPLETED",                      // enum: INITIATED, PROCESSING, COMPLETED, FAILED
  fohReferenceId: "FOH-789",
  request: { /* original request payload */ },
  response: { /* FOH response payload */ },
  metadata: {
    ipAddress: "192.168.1.1",
    deviceInfo: "Android/12",
    appVersion: "5.2.1"
  },
  createdAt: ISODate("2026-03-02T15:30:00Z"),
  updatedAt: ISODate("2026-03-02T15:30:01Z")
}
// Indexes: { transactionId: 1 } unique, { userId: 1, createdAt: -1 }, { status: 1, createdAt: -1 }

// Collection: idempotency_keys
{
  _id: ObjectId,
  key: "idem-abc-123",                     // Unique index
  operationType: "PAYMENT_OHPAY",
  userId: "user-456",
  requestHash: "sha256...",
  response: { /* cached response */ },
  status: "COMPLETED",
  createdAt: ISODate("2026-03-02T15:30:00Z"),
  expiresAt: ISODate("2026-03-03T15:30:00Z")  // TTL Index: auto-delete after 24h
}
// Indexes: { key: 1 } unique, { expiresAt: 1 } TTL

// Collection: outbox_events (Change Streams source)
{
  _id: ObjectId,
  aggregateId: "txn-uuid-123",
  aggregateType: "Payment",
  eventType: "PaymentCompleted",
  payload: {
    transactionId: "txn-uuid-123",
    userId: "user-456",
    amount: NumberDecimal("150.00"),
    method: "OHPAY",
    fohReferenceId: "FOH-789",
    timestamp: ISODate("2026-03-02T15:30:01Z")
  },
  published: false,
  createdAt: ISODate("2026-03-02T15:30:01Z"),
  publishedAt: null,
  retryCount: 0
}
// Indexes: { published: 1, createdAt: 1 }, { aggregateType: 1, aggregateId: 1 }
```

### 6.2 Outbox con MongoDB Change Streams (Netflix-inspired)

```mermaid
sequenceDiagram
    participant C as Controller
    participant S as PaymentService
    participant M as MongoDB
    participant CS as Change Stream<br/>Listener
    participant PS as GCP PubSub

    C->>S: processPayment(request)

    Note over S,M: MongoDB Multi-Document Transaction
    S->>M: INSERT payment_transactions
    S->>M: INSERT idempotency_keys
    S->>M: INSERT outbox_events (published=false)
    S->>M: COMMIT TRANSACTION
    S-->>C: PaymentResult

    Note over M,CS: Real-time (push-based, ~ms latency)
    M-->>CS: Change Stream event<br/>(INSERT on outbox_events)
    CS->>PS: Publish to PubSub topic
    CS->>M: UPDATE outbox_events<br/>SET published=true

    Note over CS: Si PubSub falla
    CS->>CS: Retry con backoff
    CS->>M: INCREMENT retryCount
    CS->>CS: Si retryCount > 5<br/>→ Dead Letter collection
```

**Ventaja vs MySQL Polling (v1):**
- MySQL: Polling cada 1s → latencia de evento: **0-1s**
- MongoDB Change Streams: Push-based → latencia de evento: **<50ms**
- No necesita scheduled job, es event-driven nativo

### 6.3 Implementación del Change Stream Listener

```java
// Pseudocódigo del Outbox Change Stream Listener
// Inspirado en Netflix Conductor + Uber Cadence

// @Component
// public class OutboxChangeStreamListener {
//
//     @PostConstruct
//     public void startListening() {
//         var pipeline = List.of(
//             Aggregates.match(Filters.eq("operationType", "insert"))
//         );
//
//         // Resume token: permite continuar desde donde se quedó tras restart
//         var options = new ChangeStreamOptions()
//             .resumeAfter(getLastResumeToken())
//             .fullDocument(FullDocument.UPDATE_LOOKUP);
//
//         mongoTemplate.getCollection("outbox_events")
//             .watch(pipeline)
//             .forEach(event -> {
//                 try {
//                     var doc = event.getFullDocument();
//                     pubSubPublisher.publish(doc.getString("eventType"), doc.get("payload"));
//                     markAsPublished(doc.getObjectId("_id"));
//                     saveResumeToken(event.getResumeToken());
//                 } catch (Exception e) {
//                     incrementRetryCount(doc.getObjectId("_id"));
//                 }
//             });
//     }
// }
```

---

## 7. DOS PROPUESTAS DE REACTIVIDAD

### 7.1 Comparativa

```mermaid
graph TB
    subgraph "PROPUESTA A: Full WebFlux (Reactive)"
        A1["Spring WebFlux + Netty"]
        A2["Project Reactor<br/>(Mono/Flux)"]
        A3["ReactiveMongoTemplate"]
        A4["ReactiveRedisTemplate"]
        A5["WebClient (non-blocking)"]
        A6["Resilience4j Reactor"]
    end

    subgraph "PROPUESTA B: Full Virtual Threads"
        B1["Spring WebMVC + Tomcat"]
        B2["java.lang.Thread.ofVirtual()<br/>(Java 25 Structured Concurrency)"]
        B3["MongoTemplate (blocking)"]
        B4["StringRedisTemplate (blocking)"]
        B5["RestClient (SB4 HTTP client)"]
        B6["Resilience4j Standard"]
    end

    style A1 fill:#51cf66,stroke:#2f9e44,color:#fff
    style B1 fill:#339af0,stroke:#1c7ed6,color:#fff
```

### 7.2 Propuesta A: Full WebFlux — Todos los microservicios

| Aspecto | Detalle |
|---------|---------|
| **Web server** | Netty (non-blocking, event loop) |
| **Programación** | Reactiva con Project Reactor (Mono/Flux) |
| **MongoDB** | `spring-boot-starter-data-mongodb-reactive` + `ReactiveMongoTemplate` |
| **Redis** | `spring-boot-starter-data-redis-reactive` + `ReactiveRedisTemplate` |
| **HTTP Client** | `WebClient` (Spring WebFlux) para llamadas a core services |
| **Concurrencia** | Event loop (4 threads) maneja 10,000+ connections |
| **Transactions** | `ReactiveMongoTransactionManager` (MongoDB multi-doc ACID) |
| **Resilience4j** | `resilience4j-reactor` (integración nativa con Mono/Flux) |
| **Change Streams** | `ReactiveChangeStreamOperation` (fully reactive) |

**Pros:**
- Máximo throughput con mínimo uso de threads
- Backpressure nativo (el consumidor controla la velocidad)
- Ideal para I/O-bound (80%+ del trabajo es esperar respuestas de core services)
- Netflix, Spotify, Twitter usan este modelo

**Contras:**
- Curva de aprendizaje empinada (Mono/Flux, onErrorResume, switchIfEmpty)
- Stack traces difíciles de leer (event loop model)
- Debugging complejo (no hay thread-per-request)
- Toda la cadena debe ser reactive (un `.block()` anula los beneficios)
- Testing más complejo (`StepVerifier` en lugar de assertions simples)

**Ejemplo de flujo de pago (WebFlux):**
```java
// public Mono<PaymentResult> processPayment(PaymentRequest request, String idempotencyKey) {
//     return idempotencyRepo.findByKey(idempotencyKey)
//         .map(cached -> cached.getResponse())                           // Si ya existe, retornar cache
//         .switchIfEmpty(
//             distributedLock.tryAcquire("payment:" + request.getUserId(), Duration.ofSeconds(30))
//                 .filter(acquired -> acquired)
//                 .switchIfEmpty(Mono.error(new ConcurrentPaymentException()))
//                 .flatMap(__ -> authTokenClient.getToken(request.getUserId()))
//                 .flatMap(token -> fohPaymentClient.execute(token, encryptor.encrypt(request)))
//                 .flatMap(fohResponse -> {
//                     var result = PaymentResult.from(fohResponse);
//                     return reactiveMongoTemplate.inTransaction()       // MongoDB ACID transaction
//                         .execute(session ->
//                             paymentRepo.save(PaymentTransaction.from(request, result))
//                                 .then(idempotencyRepo.save(idempotencyKey, result, Duration.ofHours(24)))
//                                 .then(outboxRepo.save(new OutboxEvent("PaymentCompleted", result)))
//                                 .thenReturn(result)
//                         ).single();
//                 })
//                 .doFinally(signal -> distributedLock.release("payment:" + request.getUserId()).subscribe())
//         );
// }
```

---

### 7.3 Propuesta B: Full Virtual Threads — Todos los microservicios

| Aspecto | Detalle |
|---------|---------|
| **Web server** | Tomcat (con Virtual Threads habilitados) |
| **Programación** | Imperativa (código secuencial tradicional) |
| **MongoDB** | `spring-boot-starter-data-mongodb` + `MongoTemplate` (blocking OK) |
| **Redis** | `spring-boot-starter-data-redis` + `StringRedisTemplate` (blocking OK) |
| **HTTP Client** | `RestClient` (Spring Boot 4.0 HTTP Service Client) |
| **Concurrencia** | Virtual Thread per request (~1KB stack, 100,000+ posibles) |
| **Transactions** | `MongoTransactionManager` (standard blocking ACID) |
| **Resilience4j** | Standard (`resilience4j-spring-boot3`) |
| **Change Streams** | Blocking `ChangeStreamIterable` en thread dedicado |
| **Java 25 extras** | Structured Concurrency, Scoped Values |

**Pros:**
- Código secuencial, fácil de leer y debuggear
- Stack traces normales (thread-per-request model)
- Toda librería blocking funciona sin modificación
- Testing simple (JUnit + assertions estándar)
- Menor curva de aprendizaje (es Java "normal")
- Concurrencia equivalente a WebFlux en I/O-bound workloads
- Java 25 Structured Concurrency agrega paralelismo declarativo

**Contras:**
- Sin backpressure nativo (hay que implementar rate limiting externo)
- Cada request aún ocupa un virtual thread (aunque son ~1KB)
- Pinning risk: synchronized blocks o native calls pueden pin el carrier thread
- No tan "battle-tested" como WebFlux en producción (aunque crece rápido)

**Ejemplo de flujo de pago (Virtual Threads):**
```java
// public PaymentResult processPayment(PaymentRequest request, String idempotencyKey) {
//     // Check idempotency
//     var cached = idempotencyRepo.findByKey(idempotencyKey);
//     if (cached.isPresent()) return cached.get().getResponse();
//
//     // Acquire lock
//     boolean locked = distributedLock.tryAcquire("payment:" + request.getUserId(), Duration.ofSeconds(30));
//     if (!locked) throw new ConcurrentPaymentException();
//
//     try {
//         // Get token + encrypt + execute
//         String token = authTokenClient.getToken(request.getUserId());
//         var fohReq = encryptor.encrypt(request);
//         var fohResponse = fohPaymentClient.execute(token, fohReq);
//         var result = PaymentResult.from(fohResponse);
//
//         // MongoDB ACID Transaction
//         mongoTransactionManager.execute(status -> {
//             paymentRepo.save(PaymentTransaction.from(request, result));
//             idempotencyRepo.save(idempotencyKey, result, Duration.ofHours(24));
//             outboxRepo.save(new OutboxEvent("PaymentCompleted", result));
//             return result;
//         });
//
//         return result;
//     } finally {
//         distributedLock.release("payment:" + request.getUserId());
//     }
// }
```

### 7.4 Recomendación

```mermaid
graph TB
    subgraph "Criterio de Decisión"
        C1["¿Equipo tiene experiencia<br/>en Reactive Programming?"]
        C2["¿Prioridad es máximo<br/>throughput posible?"]
        C3["¿Prioridad es velocidad<br/>de desarrollo?"]
        C4["¿Todas las libs son<br/>non-blocking compatible?"]
    end

    C1 -->|"Sí"| PA["Propuesta A<br/>WebFlux"]
    C1 -->|"No"| PB["Propuesta B<br/>Virtual Threads"]
    C2 -->|"Sí, a toda costa"| PA
    C3 -->|"Sí"| PB
    C4 -->|"No seguro"| PB

    style PA fill:#51cf66,stroke:#2f9e44,color:#fff
    style PB fill:#339af0,stroke:#1c7ed6,color:#fff
```

| Factor | WebFlux | Virtual Threads | Ganador |
|--------|---------|-----------------|---------|
| **Throughput puro** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | WebFlux (marginal) |
| **Velocidad de desarrollo** | ⭐⭐ | ⭐⭐⭐⭐⭐ | VThreads |
| **Debugging** | ⭐⭐ | ⭐⭐⭐⭐⭐ | VThreads |
| **Learning curve** | ⭐⭐ | ⭐⭐⭐⭐⭐ | VThreads |
| **Ecosystem maturity** | ⭐⭐⭐⭐ | ⭐⭐⭐ | WebFlux |
| **Future proof (Java 25+)** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | VThreads |

**Para un equipo que hoy mantiene 19 servicios imperativos, la Propuesta B (Virtual Threads) tiene menor riesgo y entrega más rápido, con performance comparable en el tipo de carga de Tunki TOH (I/O-bound con downstream services).**

---

## 8. ARQUITECTURA FINAL v2

```mermaid
graph TB
    APP["📱 App Móvil / Web<br/>(sin cambios)"]
    APIGEE["Apigee<br/>Rate Limit · Auth · Routing<br/>Canary · API Versioning"]

    APP --> APIGEE

    subgraph "7 Microservicios — Spring Boot 4.0 / Java 25"
        MS1["🟢 toh-product-ms<br/>5 endpoints<br/>Cache L1+L2"]
        MS2["🔵 toh-payment-ms<br/>7 endpoints<br/>Idempotency + Lock"]
        MS3["🟣 toh-account-ms<br/>13 endpoints<br/>EECC + AhorroH"]
        MS4["🟠 toh-card-ms<br/>7 endpoints<br/>Encryption RSA+AES"]
        MS5["🔴 toh-credit-ms<br/>11 endpoints<br/>Idempotency + Lock"]
        MS6["🟡 toh-security-ms<br/>7 endpoints<br/>PIN + OTP + Auth"]
        MS7["⚪ toh-notification-ms<br/>8 endpoints<br/>Event consumer"]
    end

    APIGEE --> MS1 & MS2 & MS3 & MS4 & MS5 & MS6

    subgraph "Shared Lib"
        LIB["toh-auth-client<br/>(~5 classes)"]
    end

    MS1 & MS2 & MS3 & MS4 & MS5 --> LIB --> MS6

    subgraph "Core Services (existentes, sin cambio)"
        CS["us-core-customer<br/>us-core-account<br/>us-core-operation<br/>us-core-user<br/>us-core-worker<br/>us-core-commerce<br/>us-component-notification<br/>us-component-cache"]
    end

    subgraph "Infraestructura"
        MONGO[("MongoDB 7.x<br/>Replica Set<br/>DB per service")]
        REDIS[("Redis Cluster<br/>6 nodos<br/>Cache + Locks")]
        PUBSUB["GCP Pub/Sub<br/>Events"]
    end

    FOH[("FOH APIs<br/>(via core services)")]

    MS1 & MS2 & MS3 & MS4 & MS5 & MS6 --> CS --> FOH
    MS7 --> CS
    MS1 & MS2 & MS3 & MS4 & MS5 & MS6 --> MONGO
    MS1 & MS2 & MS3 & MS4 & MS5 & MS6 --> REDIS
    MS2 & MS5 & MS7 --> PUBSUB
    PUBSUB --> MS7

    style MS1 fill:#51cf66,stroke:#2f9e44,color:#fff
    style MS2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style MS3 fill:#b197fc,stroke:#7950f2,color:#fff
    style MS4 fill:#ff922b,stroke:#e8590c,color:#fff
    style MS5 fill:#ff6b6b,stroke:#e03131,color:#fff
    style MS6 fill:#fcc419,stroke:#f59f00
    style MS7 fill:#dee2e6,stroke:#868e96
    style MONGO fill:#00684a,stroke:#004d40,color:#fff
    style REDIS fill:#ff6b6b,stroke:#e03131,color:#fff
```

---

## 9. DIAGRAMAS C4 — MODELO DE ARQUITECTURA v2

El modelo C4 (Context, Containers, Components, Code) proporciona 4 niveles de zoom para comunicar la arquitectura del sistema de forma progresiva: desde la visión ejecutiva hasta el detalle de implementación.

### 9.1 C4 Level 1 — System Context

> **Audiencia:** LT, stakeholders no técnicos
> **Pregunta que responde:** ¿Qué es Tunki TOH y con qué sistemas interactúa?

```mermaid
graph TB
    subgraph "Usuarios"
        U1["👤 Cliente Tarjeta OH<br/><i>Consulta productos, realiza pagos,<br/>gestiona tarjeta desde la App</i>"]
        U2["👤 Operador BackOffice<br/><i>Gestión de campañas,<br/>soporte al cliente</i>"]
    end

    subgraph boundary [" "]
        TOH["🏦 Tunki TOH Platform<br/><br/><i>Plataforma de gestión integral<br/>de Tarjeta OH: pagos, créditos,<br/>consultas y seguridad</i><br/><br/>Spring Boot 4.0 · Java 25<br/>MongoDB · Redis"]
    end

    subgraph "Sistemas Externos"
        APIGEE["🌐 Apigee API Gateway<br/><i>Rate Limiting, Routing,<br/>API Key Validation</i>"]
        CORE["🏛️ Core Services Internos<br/><i>9 microservicios upstream:<br/>customer, account, operation,<br/>user, worker, commerce,<br/>notification, cache, profile</i>"]
        PUBSUB["☁️ GCP Pub/Sub<br/><i>Event Bus para comunicación<br/>asíncrona entre dominios</i>"]
        AHORRAMAS["🏪 Ahorramas API<br/><i>Pagos en tiendas<br/>Ahorramas (externo)</i>"]
    end

    U1 -->|"HTTPS/REST<br/>App Móvil / Web"| APIGEE
    U2 -->|"HTTPS/REST<br/>Portal BackOffice"| APIGEE
    APIGEE -->|"HTTPS/REST<br/>Routing por path"| TOH
    TOH -->|"HTTPS/REST<br/>Queries + Commands"| CORE
    TOH -->|"Pub/Sub<br/>Eventos de dominio"| PUBSUB
    PUBSUB -->|"Push subscriptions<br/>Event consumers"| TOH
    TOH -->|"HTTPS/REST<br/>Pagos externos"| AHORRAMAS

    style TOH fill:#339af0,stroke:#1c7ed6,color:#fff,stroke-width:3px
    style APIGEE fill:#748ffc,stroke:#4c6ef5,color:#fff
    style CORE fill:#ff922b,stroke:#e8590c,color:#fff
    style PUBSUB fill:#51cf66,stroke:#2f9e44,color:#fff
    style AHORRAMAS fill:#fcc419,stroke:#f59f00
```

---

### 9.2 C4 Level 2 — Container Diagram

> **Audiencia:** Arquitectos, Tech Leads
> **Pregunta que responde:** ¿Cuáles son las piezas desplegables del sistema y cómo se comunican?

```mermaid
graph TB
    APP["📱 App Móvil / Web<br/><i>React Native + WebView</i>"]
    APIGEE["🌐 Apigee<br/><i>API Gateway</i><br/>Rate Limit · Routing · Auth"]

    APP -->|"HTTPS"| APIGEE

    subgraph toh ["Tunki TOH Platform"]
        direction TB

        subgraph read ["Containers Read-Heavy"]
            MS1["🟢 toh-product-ms<br/><i>Spring Boot 4.0</i><br/>5 endpoints<br/>Catálogo · Campañas"]
            MS3["🟣 toh-account-ms<br/><i>Spring Boot 4.0</i><br/>13 endpoints<br/>EECC · Movimientos · AhorroH"]
        end

        subgraph write ["Containers Write-Heavy"]
            MS2["🔵 toh-payment-ms<br/><i>Spring Boot 4.0</i><br/>7 endpoints<br/>Pagos · Idempotency"]
            MS5["🔴 toh-credit-ms<br/><i>Spring Boot 4.0</i><br/>11 endpoints<br/>Avances · Créditos"]
        end

        subgraph mixed ["Containers Mixtos"]
            MS4["🟠 toh-card-ms<br/><i>Spring Boot 4.0</i><br/>7 endpoints<br/>Datos Tarjeta · Config"]
            MS6["🟡 toh-security-ms<br/><i>Spring Boot 4.0</i><br/>7 endpoints<br/>PIN · OTP · Auth Tokens"]
        end

        subgraph async ["Container Event-Driven"]
            MS7["⚪ toh-notification-ms<br/><i>Spring Boot 4.0</i><br/>8 endpoints + PubSub consumers<br/>Eventos · Notificaciones"]
        end

        subgraph lib ["Shared Library"]
            LIB["📦 toh-auth-client<br/><i>~5 classes</i><br/>Token acquisition + Redis cache"]
        end
    end

    subgraph data ["Data Stores"]
        MONGO_PROD[("🍃 MongoDB<br/>toh_product")]
        MONGO_PAY[("🍃 MongoDB<br/>toh_payment")]
        MONGO_ACC[("🍃 MongoDB<br/>toh_account")]
        MONGO_CARD[("🍃 MongoDB<br/>toh_card")]
        MONGO_CRED[("🍃 MongoDB<br/>toh_credit")]
        MONGO_SEC[("🍃 MongoDB<br/>toh_security")]
        MONGO_NOTIF[("🍃 MongoDB<br/>toh_notification")]
        REDIS[("🔴 Redis Cluster<br/>6 nodos<br/>Cache L1/L2 + Locks")]
    end

    subgraph external ["Sistemas Externos"]
        CORE["🏛️ Core Services<br/>(9 microservicios)"]
        PUBSUB["☁️ GCP Pub/Sub"]
    end

    APIGEE --> MS1 & MS2 & MS3 & MS4 & MS5 & MS6

    MS1 --> MONGO_PROD
    MS2 --> MONGO_PAY
    MS3 --> MONGO_ACC
    MS4 --> MONGO_CARD
    MS5 --> MONGO_CRED
    MS6 --> MONGO_SEC
    MS7 --> MONGO_NOTIF

    MS1 & MS2 & MS3 & MS4 & MS5 & MS6 --> REDIS

    MS1 & MS2 & MS3 & MS4 & MS5 --> LIB
    LIB -->|"HTTP GET token"| MS6

    MS1 & MS2 & MS3 & MS4 & MS5 & MS6 --> CORE
    MS7 --> CORE
    MS2 & MS5 -->|"Publish events"| PUBSUB
    PUBSUB -->|"Subscribe"| MS7

    style MS1 fill:#51cf66,stroke:#2f9e44,color:#fff
    style MS2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style MS3 fill:#b197fc,stroke:#7950f2,color:#fff
    style MS4 fill:#ff922b,stroke:#e8590c,color:#fff
    style MS5 fill:#ff6b6b,stroke:#e03131,color:#fff
    style MS6 fill:#fcc419,stroke:#f59f00
    style MS7 fill:#dee2e6,stroke:#868e96
    style REDIS fill:#ff6b6b,stroke:#e03131,color:#fff
```

> **Nota:** Cada microservicio tiene su **propia base de datos MongoDB** (database-per-service pattern). Redis Cluster es compartido pero con namespaces lógicos por servicio.

---

### 9.3 C4 Level 3 — Component Diagrams

#### 9.3.1 Component: `toh-payment-ms` (Write-Heavy, Alta Concurrencia)

> **Pregunta que responde:** ¿Qué componentes internos tiene el microservicio más crítico?

```mermaid
graph TB
    subgraph external ["Interfaces Externas"]
        APIGEE["Apigee"]
        CS_ACC["us-core-account"]
        CS_OPS["us-core-operation"]
        PUBSUB["GCP Pub/Sub"]
    end

    subgraph payment ["toh-payment-ms"]
        direction TB

        subgraph api ["API Layer"]
            CTRL["PaymentController<br/><i>REST endpoints<br/>@EndpointTimeout per-method</i>"]
            VAL["RequestValidator<br/><i>Bean Validation +<br/>Custom validators</i>"]
            EH["GlobalExceptionHandler<br/><i>Manejo uniforme de errores<br/>ProblemDetail RFC-9457</i>"]
        end

        subgraph domain ["Domain Layer"]
            OHPAY["OhPayService<br/><i>Lógica de pago OhPay<br/>Encryption + Validation</i>"]
            AHORR["AhorramasService<br/><i>Lógica de pago Ahorramas<br/>External API integration</i>"]
            DEBIT["DebitService<br/><i>Facturación débito<br/>Billing confirmation</i>"]
        end

        subgraph patterns ["Concurrency Patterns"]
            IDEMP["IdempotencyManager<br/><i>Check/Save idempotency key<br/>MongoDB TTL 24h</i>"]
            LOCK["DistributedLockManager<br/><i>Redis SETNX + TTL 30s<br/>Prevent double-submit</i>"]
            OUTBOX["OutboxEventPublisher<br/><i>Save event to outbox collection<br/>Within same transaction</i>"]
        end

        subgraph infra ["Infrastructure Layer"]
            REPO["PaymentRepository<br/><i>MongoTemplate/ReactiveMongoTemplate<br/>payment_transactions collection</i>"]
            IDEM_REPO["IdempotencyRepository<br/><i>idempotency_keys collection<br/>TTL index auto-expire</i>"]
            OUTBOX_REPO["OutboxRepository<br/><i>outbox_events collection<br/>Change Stream source</i>"]
            AUTH["AuthTokenClient<br/><i>toh-auth-client lib<br/>Token cache Redis TTL 250s</i>"]
            ENCRYPT["EncryptionService<br/><i>RSA+AES para payloads<br/>tunki-encrypt-util</i>"]
            FOH_CLIENT["CoreServiceClient<br/><i>HTTP Service Client (SB4)<br/>Resilience4j per-endpoint</i>"]
        end

        subgraph stream ["Change Stream Listener"]
            CSL["OutboxChangeStreamListener<br/><i>Watch outbox_events inserts<br/>Publish to PubSub<br/>Resume token persistence</i>"]
        end
    end

    APIGEE --> CTRL
    CTRL --> VAL --> OHPAY & AHORR & DEBIT
    CTRL --> EH

    OHPAY & AHORR & DEBIT --> IDEMP
    OHPAY & AHORR & DEBIT --> LOCK
    OHPAY & AHORR & DEBIT --> OUTBOX

    OHPAY & AHORR & DEBIT --> REPO
    IDEMP --> IDEM_REPO
    OUTBOX --> OUTBOX_REPO

    OHPAY & AHORR & DEBIT --> AUTH
    OHPAY & AHORR & DEBIT --> ENCRYPT
    OHPAY & AHORR & DEBIT --> FOH_CLIENT

    FOH_CLIENT --> CS_ACC & CS_OPS
    AUTH -->|"HTTP"| MS6_EXT["toh-security-ms"]
    CSL --> OUTBOX_REPO
    CSL --> PUBSUB

    style CTRL fill:#339af0,stroke:#1c7ed6,color:#fff
    style OHPAY fill:#51cf66,stroke:#2f9e44,color:#fff
    style AHORR fill:#51cf66,stroke:#2f9e44,color:#fff
    style DEBIT fill:#51cf66,stroke:#2f9e44,color:#fff
    style IDEMP fill:#fcc419,stroke:#f59f00
    style LOCK fill:#ff6b6b,stroke:#e03131,color:#fff
    style OUTBOX fill:#b197fc,stroke:#7950f2,color:#fff
    style CSL fill:#ff922b,stroke:#e8590c,color:#fff
```

---

#### 9.3.2 Component: `toh-security-ms` (Cross-Cutting, Auth + PIN + OTP)

```mermaid
graph TB
    subgraph external ["Interfaces Externas"]
        APIGEE["Apigee"]
        AUTH_LIB["toh-auth-client<br/>(usado por los otros 6 MS)"]
        CS_USER["us-core-user"]
        CS_CACHE["us-component-cache"]
    end

    subgraph security ["toh-security-ms"]
        direction TB

        subgraph api ["API Layer"]
            PIN_CTRL["PinController<br/><i>POST /security/pin/change</i>"]
            OTP_CTRL["OtpController<br/><i>POST /security/otp/*</i>"]
            AUTH_CTRL["AuthController<br/><i>POST /security/auth/token/*</i>"]
            SIGN_CTRL["SignInController<br/><i>POST /security/sign-in</i>"]
        end

        subgraph domain ["Domain Layer"]
            PIN_SVC["PinChangeService<br/><i>Validación + Encryption<br/>Attempt counting (max 3)</i>"]
            OTP_SVC["OtpService<br/><i>Generate (SMS/Email)<br/>Validate (TTL 5min)</i>"]
            AUTH_SVC["AuthTokenService<br/><i>Token rotation<br/>Multi-type tokens</i>"]
            SIGN_SVC["SignInService<br/><i>User authentication<br/>Session creation</i>"]
        end

        subgraph infra ["Infrastructure Layer"]
            PIN_REPO["PinAttemptsRepository<br/><i>pin_attempts collection<br/>TTL 24h auto-reset</i>"]
            OTP_REPO["OtpSessionRepository<br/><i>otp_sessions collection<br/>TTL 5min auto-expire</i>"]
            TOKEN_REPO["AuthTokenRepository<br/><i>auth_tokens collection<br/>TTL-based rotation</i>"]
            ENCRYPT["EncryptionService<br/><i>RSA+AES PIN encryption</i>"]
            CORE_CLIENT["CoreServiceClient<br/><i>HTTP → us-core-user<br/>HTTP → us-component-cache</i>"]
            REDIS_CACHE["RedisTokenCache<br/><i>Token cache TTL 250s<br/>Reduce core service calls</i>"]
        end
    end

    APIGEE --> PIN_CTRL & OTP_CTRL & SIGN_CTRL
    AUTH_LIB -->|"HTTP internal"| AUTH_CTRL

    PIN_CTRL --> PIN_SVC --> PIN_REPO
    PIN_SVC --> ENCRYPT
    OTP_CTRL --> OTP_SVC --> OTP_REPO
    AUTH_CTRL --> AUTH_SVC --> TOKEN_REPO
    AUTH_SVC --> REDIS_CACHE
    SIGN_CTRL --> SIGN_SVC

    PIN_SVC & SIGN_SVC --> CORE_CLIENT
    CORE_CLIENT --> CS_USER & CS_CACHE

    style PIN_CTRL fill:#fcc419,stroke:#f59f00
    style OTP_CTRL fill:#fcc419,stroke:#f59f00
    style AUTH_CTRL fill:#fcc419,stroke:#f59f00
    style SIGN_CTRL fill:#fcc419,stroke:#f59f00
    style PIN_SVC fill:#51cf66,stroke:#2f9e44,color:#fff
    style OTP_SVC fill:#51cf66,stroke:#2f9e44,color:#fff
    style AUTH_SVC fill:#51cf66,stroke:#2f9e44,color:#fff
    style SIGN_SVC fill:#51cf66,stroke:#2f9e44,color:#fff
```

---

#### 9.3.3 Component: `toh-notification-ms` (Event-Driven, Absorbe ext-foh)

```mermaid
graph TB
    subgraph external ["Interfaces Externas"]
        APIGEE["Apigee<br/>(callbacks externos)"]
        PUBSUB["GCP Pub/Sub"]
        CS_CUST["us-core-customer"]
        CS_USER["us-core-user"]
        CS_ACC["us-core-account"]
        CS_OPS["us-core-operation"]
        CS_WORK["us-core-worker"]
        CS_COMM["us-core-commerce"]
        CS_NOTIF["us-component-notification"]
        CS_CACHE["us-component-cache"]
    end

    subgraph notification ["toh-notification-ms"]
        direction TB

        subgraph api ["REST API (Callbacks)"]
            USER_CTRL["UserDataController<br/><i>GET /financial-user<br/>PUT /user-email, /user-phone<br/>GET /data-user</i>"]
            CASHOUT_CTRL["CashOutController<br/><i>PUT /disbursements<br/>GET /processor/data-user</i>"]
            TXN_CTRL["TransactionController<br/><i>POST /transaction<br/>POST /interop-transaction</i>"]
        end

        subgraph consumers ["PubSub Consumers"]
            PAY_CONSUMER["PaymentEventConsumer<br/><i>Consume payment.completed<br/>Trigger notification flow</i>"]
            CREDIT_CONSUMER["CreditEventConsumer<br/><i>Consume credit.disbursed<br/>Process cashout confirmation</i>"]
            INTEROP_CONSUMER["InteropEventConsumer<br/><i>Consume interop events<br/>CCE transfer notifications</i>"]
        end

        subgraph domain ["Domain Layer"]
            USER_SVC["UserDataService<br/><i>CRUD usuario financiero<br/>(absorbe ext-foh user logic)</i>"]
            CASHOUT_SVC["CashOutService<br/><i>Disbursement tracking<br/>Processor coordination</i>"]
            NOTIF_SVC["NotificationDispatcher<br/><i>Email, SMS routing<br/>Template management</i>"]
            INTEROP_SVC["InteropService<br/><i>CCE transfers<br/>Phone-based routing</i>"]
        end

        subgraph publishers ["PubSub Publishers"]
            PUB["EventPublisher<br/><i>incorporate-started<br/>savings-operation-completed<br/>savings-operation-failed<br/>interop-cce-transfer-*<br/>interop-cce-update-phone</i>"]
        end

        subgraph infra ["Infrastructure"]
            REPO["NotificationLogRepository<br/><i>notification_log collection</i>"]
            CASHOUT_REPO["CashOutRepository<br/><i>cashout_confirmations collection</i>"]
            CORE_CLIENT["CoreServiceClient<br/><i>HTTP → 8 core services<br/>Direct connections (no ext-foh)</i>"]
        end
    end

    APIGEE --> USER_CTRL & CASHOUT_CTRL & TXN_CTRL
    PUBSUB -->|"Subscribe"| PAY_CONSUMER & CREDIT_CONSUMER & INTEROP_CONSUMER

    USER_CTRL --> USER_SVC
    CASHOUT_CTRL --> CASHOUT_SVC
    TXN_CTRL --> NOTIF_SVC
    PAY_CONSUMER --> NOTIF_SVC
    CREDIT_CONSUMER --> CASHOUT_SVC
    INTEROP_CONSUMER --> INTEROP_SVC

    USER_SVC & CASHOUT_SVC & NOTIF_SVC & INTEROP_SVC --> CORE_CLIENT
    USER_SVC & NOTIF_SVC --> REPO
    CASHOUT_SVC --> CASHOUT_REPO
    NOTIF_SVC & INTEROP_SVC --> PUB --> PUBSUB

    CORE_CLIENT --> CS_CUST & CS_USER & CS_ACC & CS_OPS
    CORE_CLIENT --> CS_WORK & CS_COMM & CS_NOTIF & CS_CACHE

    style USER_CTRL fill:#dee2e6,stroke:#868e96
    style CASHOUT_CTRL fill:#dee2e6,stroke:#868e96
    style TXN_CTRL fill:#dee2e6,stroke:#868e96
    style PAY_CONSUMER fill:#ff922b,stroke:#e8590c,color:#fff
    style CREDIT_CONSUMER fill:#ff922b,stroke:#e8590c,color:#fff
    style INTEROP_CONSUMER fill:#ff922b,stroke:#e8590c,color:#fff
    style PUB fill:#b197fc,stroke:#7950f2,color:#fff
```

---

#### 9.3.4 Component: `toh-account-ms` (Read-Heavy, 13 Endpoints)

```mermaid
graph TB
    subgraph external ["Interfaces Externas"]
        APIGEE["Apigee"]
        CS_ACC["us-core-account"]
        CS_OPS["us-core-operation"]
    end

    subgraph account ["toh-account-ms"]
        direction TB

        subgraph api ["API Layer"]
            EECC_CTRL["StatementController<br/><i>5 endpoints EECC<br/>details, billing-cycles,<br/>consolidated, groups, pdf</i>"]
            TXN_CTRL["TransactionController<br/><i>GET /transactions<br/>Historial de movimientos</i>"]
            SAVINGS_CTRL["SavingsController<br/><i>3 endpoints AhorroH<br/>balance, details, movements</i>"]
            QUOTA_CTRL["QuotaController<br/><i>4 endpoints cuotas/diferidos<br/>quotas, installment-plans,<br/>defer, payment-detail</i>"]
        end

        subgraph domain ["Domain Layer"]
            EECC_SVC["StatementService<br/><i>EECC processing<br/>PDF link generation</i>"]
            TXN_SVC["TransactionService<br/><i>Movement history<br/>Pagination + filters</i>"]
            SAVINGS_SVC["SavingsService<br/><i>AhorroH balance<br/>Savings operations</i>"]
            QUOTA_SVC["QuotaService<br/><i>Installment plans<br/>Defer/Reschedule options</i>"]
        end

        subgraph cache ["Multi-Level Cache"]
            L1["☕ L1: Caffeine<br/><i>In-process, TTL 2-10min<br/>Statements: 5min<br/>Transactions: 2min</i>"]
            L2["🔴 L2: Redis<br/><i>Distributed, TTL 15-60min<br/>Statements: 30min<br/>Savings: 15min</i>"]
        end

        subgraph infra ["Infrastructure Layer"]
            REPO["AccountCacheRepository<br/><i>account_cache collection<br/>Cache de consultas</i>"]
            AUTH["AuthTokenClient<br/><i>toh-auth-client lib</i>"]
            CORE_CLIENT["CoreServiceClient<br/><i>HTTP → core-account<br/>HTTP → core-operation</i>"]
        end
    end

    APIGEE --> EECC_CTRL & TXN_CTRL & SAVINGS_CTRL & QUOTA_CTRL

    EECC_CTRL --> EECC_SVC
    TXN_CTRL --> TXN_SVC
    SAVINGS_CTRL --> SAVINGS_SVC
    QUOTA_CTRL --> QUOTA_SVC

    EECC_SVC & TXN_SVC & SAVINGS_SVC & QUOTA_SVC --> L1 --> L2

    EECC_SVC & TXN_SVC & SAVINGS_SVC & QUOTA_SVC --> CORE_CLIENT
    EECC_SVC & TXN_SVC & SAVINGS_SVC & QUOTA_SVC --> AUTH
    EECC_SVC --> REPO

    CORE_CLIENT --> CS_ACC & CS_OPS

    style EECC_CTRL fill:#b197fc,stroke:#7950f2,color:#fff
    style TXN_CTRL fill:#b197fc,stroke:#7950f2,color:#fff
    style SAVINGS_CTRL fill:#b197fc,stroke:#7950f2,color:#fff
    style QUOTA_CTRL fill:#b197fc,stroke:#7950f2,color:#fff
    style L1 fill:#d3f9d8,stroke:#2f9e44
    style L2 fill:#ff6b6b,stroke:#e03131,color:#fff
```

---

#### 9.3.5 Component: `toh-credit-ms` (Write-Heavy, Desembolsos)

```mermaid
graph TB
    subgraph external ["Interfaces Externas"]
        APIGEE["Apigee"]
        CS_ACC["us-core-account"]
        CS_OPS["us-core-operation"]
        PUBSUB["GCP Pub/Sub"]
    end

    subgraph credit ["toh-credit-ms"]
        direction TB

        subgraph api ["API Layer"]
            ADV_CTRL["CashAdvanceController<br/><i>POST /cash-advance<br/>POST /cash-advance/simulation</i>"]
            CRED_CTRL["CashCreditController<br/><i>POST /cash-credit<br/>POST /simulation<br/>GET /campaign, /validation</i>"]
            LINE_CTRL["CreditLineController<br/><i>POST /credit-line</i>"]
            INST_CTRL["InstallmentController<br/><i>POST /installment-plan<br/>POST /defer/reschedule</i>"]
            BANK_CTRL["BankAccountController<br/><i>POST /validate<br/>POST /detail</i>"]
        end

        subgraph domain ["Domain Layer"]
            ADV_SVC["CashAdvanceService<br/><i>Avance efectivo<br/>Simulation engine</i>"]
            CRED_SVC["CashCreditService<br/><i>Disef/MaxiCash<br/>Campaign validation</i>"]
            LINE_SVC["CreditLineService<br/><i>Line increment<br/>Approval flow</i>"]
            INST_SVC["InstallmentService<br/><i>Plan creation<br/>Reschedule logic</i>"]
        end

        subgraph patterns ["Concurrency Patterns"]
            IDEMP["IdempotencyManager<br/><i>Mandatory on all POST</i>"]
            LOCK["DistributedLock<br/><i>Redis SETNX per user</i>"]
            OUTBOX["OutboxPublisher<br/><i>MongoDB → Change Streams</i>"]
        end

        subgraph infra ["Infrastructure"]
            REPO["CreditTransactionRepo<br/><i>credit_transactions</i>"]
            AUTH["AuthTokenClient"]
            ENCRYPT["EncryptionService"]
            CORE_CLIENT["CoreServiceClient"]
            CSL["OutboxChangeStreamListener<br/><i>→ GCP Pub/Sub</i>"]
        end
    end

    APIGEE --> ADV_CTRL & CRED_CTRL & LINE_CTRL & INST_CTRL & BANK_CTRL

    ADV_CTRL --> ADV_SVC
    CRED_CTRL --> CRED_SVC
    LINE_CTRL --> LINE_SVC
    INST_CTRL --> INST_SVC

    ADV_SVC & CRED_SVC & LINE_SVC & INST_SVC --> IDEMP & LOCK & OUTBOX
    ADV_SVC & CRED_SVC & LINE_SVC & INST_SVC --> REPO & AUTH & ENCRYPT & CORE_CLIENT
    OUTBOX --> CSL --> PUBSUB
    CORE_CLIENT --> CS_ACC & CS_OPS

    style ADV_CTRL fill:#ff6b6b,stroke:#e03131,color:#fff
    style CRED_CTRL fill:#ff6b6b,stroke:#e03131,color:#fff
    style LINE_CTRL fill:#ff6b6b,stroke:#e03131,color:#fff
    style INST_CTRL fill:#ff6b6b,stroke:#e03131,color:#fff
    style IDEMP fill:#fcc419,stroke:#f59f00
    style LOCK fill:#ff922b,stroke:#e8590c,color:#fff
    style CSL fill:#b197fc,stroke:#7950f2,color:#fff
```

---

#### 9.3.6 Component: `toh-card-ms` (Datos Sensibles, Encryption)

```mermaid
graph TB
    subgraph external ["Interfaces Externas"]
        APIGEE["Apigee"]
        CS_CUST["us-core-customer"]
        CS_ACC["us-core-account"]
        CS_CACHE["us-component-cache"]
    end

    subgraph card ["toh-card-ms"]
        direction TB

        subgraph api ["API Layer"]
            DATA_CTRL["CardDataController<br/><i>POST /card/data<br/>Requiere OTP previo</i>"]
            CONFIG_CTRL["CardConfigController<br/><i>POST /card/config<br/>POST /card/operation<br/>GET /card/config/check</i>"]
            REVIEW_CTRL["CardReviewController<br/><i>GET /card/review</i>"]
            CUST_CTRL["CustomerController<br/><i>GET /card/customer<br/>GET /card/customer/validation</i>"]
        end

        subgraph domain ["Domain Layer"]
            DATA_SVC["CardDataService<br/><i>Decrypt from core service<br/>Re-encrypt for client<br/>NUNCA cachear datos</i>"]
            CONFIG_SVC["CardConfigService<br/><i>Internet on/off<br/>Foreign on/off<br/>Block/Activate</i>"]
            REVIEW_SVC["CardReviewService<br/><i>Card listing<br/>Status tracking</i>"]
            CUST_SVC["CustomerValidationService<br/><i>Customer data<br/>Eligibility check</i>"]
        end

        subgraph security ["Security Layer"]
            RSA["RSAEncryptor<br/><i>Public/Private key pair<br/>Payload encryption</i>"]
            AES["AESEncryptor<br/><i>Symmetric key<br/>Data field encryption</i>"]
            OTP_VAL["OTPPreValidator<br/><i>Call toh-security-ms<br/>Verify OTP before data access</i>"]
        end

        subgraph infra ["Infrastructure"]
            REPO["CardOperationsLogRepo<br/><i>card_operations_log<br/>Audit trail</i>"]
            AUTH["AuthTokenClient"]
            CORE_CLIENT["CoreServiceClient"]
        end
    end

    APIGEE --> DATA_CTRL & CONFIG_CTRL & REVIEW_CTRL & CUST_CTRL

    DATA_CTRL --> OTP_VAL --> DATA_SVC
    DATA_SVC --> RSA & AES
    CONFIG_CTRL --> CONFIG_SVC
    REVIEW_CTRL --> REVIEW_SVC
    CUST_CTRL --> CUST_SVC

    DATA_SVC & CONFIG_SVC & REVIEW_SVC & CUST_SVC --> AUTH & CORE_CLIENT
    CONFIG_SVC & DATA_SVC --> REPO
    CORE_CLIENT --> CS_CUST & CS_ACC & CS_CACHE

    style DATA_CTRL fill:#ff922b,stroke:#e8590c,color:#fff
    style CONFIG_CTRL fill:#ff922b,stroke:#e8590c,color:#fff
    style RSA fill:#ff6b6b,stroke:#e03131,color:#fff
    style AES fill:#ff6b6b,stroke:#e03131,color:#fff
    style OTP_VAL fill:#fcc419,stroke:#f59f00
```

---

### 9.4 C4 Level 4 — Code: Flujo de Pago End-to-End

> **Audiencia:** Desarrolladores
> **Pregunta que responde:** ¿Cómo se implementa el flujo más crítico a nivel de código?

```mermaid
sequenceDiagram
    autonumber
    participant Client as 📱 App
    participant Apigee as 🌐 Apigee
    participant Ctrl as PaymentController
    participant Val as RequestValidator
    participant Idemp as IdempotencyManager
    participant Lock as DistributedLock<br/>(Redis SETNX)
    participant Auth as AuthTokenClient<br/>(toh-auth-client)
    participant Sec as toh-security-ms
    participant Enc as EncryptionService
    participant Svc as OhPayService
    participant Core as us-core-account
    participant Mongo as MongoDB
    participant CS as ChangeStreamListener
    participant PubSub as GCP Pub/Sub

    Client->>Apigee: POST /payments/ohpay<br/>X-Idempotency-Key: idem-123
    Apigee->>Ctrl: Forward (rate limited)

    Note over Ctrl: @EndpointTimeout(duration="10s",<br/>circuitBreaker="foh-payment-write")

    Ctrl->>Val: validate(request)
    Val-->>Ctrl: OK

    Ctrl->>Idemp: checkIdempotency("idem-123")
    Idemp->>Mongo: findByKey("idem-123")<br/>in idempotency_keys

    alt Key exists (duplicate request)
        Mongo-->>Idemp: cached response
        Idemp-->>Ctrl: return cached
        Ctrl-->>Client: 200 OK (cached)
    end

    Idemp-->>Ctrl: not found (new request)

    Ctrl->>Lock: tryAcquire("payment:user-456", 30s)
    Lock->>Lock: Redis SETNX lock:payment:user-456

    alt Lock not acquired
        Lock-->>Ctrl: false
        Ctrl-->>Client: 429 Too Many Requests
    end

    Lock-->>Ctrl: true (locked)

    Ctrl->>Auth: getToken("user-456")
    Auth->>Auth: Check Redis cache (TTL 250s)

    alt Token cached
        Auth-->>Ctrl: cached token
    else Token expired
        Auth->>Sec: POST /security/auth/token
        Sec-->>Auth: new token
        Auth->>Auth: Cache in Redis
        Auth-->>Ctrl: new token
    end

    Ctrl->>Enc: encrypt(request, publicKey)
    Enc-->>Ctrl: encrypted payload

    Ctrl->>Svc: processOhpay(token, encryptedPayload)
    Svc->>Core: POST /core-account/payment<br/>(encrypted, with FOH token)
    Core-->>Svc: FOH response

    Note over Svc,Mongo: MongoDB Multi-Doc ACID Transaction

    Svc->>Mongo: INSERT payment_transactions
    Svc->>Mongo: INSERT idempotency_keys (TTL 24h)
    Svc->>Mongo: INSERT outbox_events (published=false)
    Svc->>Mongo: COMMIT TRANSACTION

    Svc-->>Ctrl: PaymentResult
    Ctrl->>Lock: release("payment:user-456")
    Ctrl-->>Client: 200 OK (PaymentResult)

    Note over Mongo,PubSub: Async — Change Stream (~50ms latency)

    Mongo-->>CS: Change event (INSERT outbox)
    CS->>PubSub: Publish "PaymentCompleted"
    CS->>Mongo: UPDATE outbox SET published=true
```

---

### 9.5 C4 Level 4 — Code: Diagrama de Clases (toh-payment-ms)

```mermaid
classDiagram
    direction TB

    class PaymentController {
        +processOhpay(PaymentRequest, String idempotencyKey) PaymentResult
        +processAhorramas(PaymentRequest, String idempotencyKey) PaymentResult
        +processDebitBilling(DebitRequest, String idempotencyKey) PaymentResult
        +getDebitConfirmation(String orderNumber) DebitConfirmation
        +getPaymentDetails() PaymentDetails
        +getPaymentAccounts() List~PaymentAccount~
        +validateNextStep(ValidationRequest) ValidationResult
    }

    class OhPayService {
        -IdempotencyManager idempotencyManager
        -DistributedLockManager lockManager
        -OutboxEventPublisher outboxPublisher
        -CoreServiceClient coreClient
        -EncryptionService encryptor
        +process(PaymentRequest, String idempotencyKey) PaymentResult
    }

    class AhorramasService {
        -IdempotencyManager idempotencyManager
        -DistributedLockManager lockManager
        -OutboxEventPublisher outboxPublisher
        -AhorramasExternalClient ahorramasClient
        +process(PaymentRequest, String idempotencyKey) PaymentResult
    }

    class IdempotencyManager {
        -IdempotencyRepository repo
        +check(String key) Optional~CachedResponse~
        +save(String key, Object response, Duration ttl) void
    }

    class DistributedLockManager {
        -ReactiveStringRedisTemplate redisTemplate
        +tryAcquire(String resource, Duration ttl) boolean
        +release(String resource) void
    }

    class OutboxEventPublisher {
        -OutboxRepository repo
        +publish(String eventType, Object payload) void
    }

    class OutboxChangeStreamListener {
        -MongoTemplate mongoTemplate
        -PubSubPublisher pubSubPublisher
        +startListening() void
        -processEvent(ChangeStreamDocument) void
        -saveResumeToken(BsonDocument) void
    }

    class CoreServiceClient {
        -HttpServiceProxyFactory proxyFactory
        -AuthTokenClient authClient
        +executePayment(String token, EncryptedPayload) FohResponse
        +queryAccount(String token, String accountId) AccountInfo
    }

    class PaymentTransaction {
        +ObjectId id
        +String transactionId
        +String userId
        +PaymentMethod method
        +BigDecimal amount
        +String currency
        +TransactionStatus status
        +String fohReferenceId
        +Instant createdAt
    }

    class IdempotencyKey {
        +ObjectId id
        +String key
        +String operationType
        +String requestHash
        +Object response
        +Instant expiresAt
    }

    class OutboxEvent {
        +ObjectId id
        +String aggregateId
        +String aggregateType
        +String eventType
        +Object payload
        +boolean published
        +int retryCount
    }

    PaymentController --> OhPayService
    PaymentController --> AhorramasService
    OhPayService --> IdempotencyManager
    OhPayService --> DistributedLockManager
    OhPayService --> OutboxEventPublisher
    OhPayService --> CoreServiceClient
    AhorramasService --> IdempotencyManager
    AhorramasService --> DistributedLockManager
    AhorramasService --> OutboxEventPublisher
    OutboxEventPublisher ..> OutboxEvent : creates
    OutboxChangeStreamListener ..> OutboxEvent : watches
    OhPayService ..> PaymentTransaction : creates
    IdempotencyManager ..> IdempotencyKey : manages
```

---

### 9.6 C4 Deployment Diagram — Infraestructura GCP

> **Audiencia:** DevOps, Infraestructura
> **Pregunta que responde:** ¿Dónde y cómo se despliegan los contenedores?

```mermaid
graph TB
    subgraph internet ["Internet"]
        CLIENT["📱 App / Web Clients"]
    end

    subgraph gcp ["Google Cloud Platform"]

        subgraph edge ["Edge Layer"]
            APIGEE["🌐 Apigee API Gateway<br/><i>Rate Limit: 1000 req/s<br/>API Key + JWT validation</i>"]
        end

        subgraph gke ["GKE Cluster (Kubernetes)"]
            subgraph ns_prod ["Namespace: toh-production"]
                subgraph deploy_read ["Deployments Read-Heavy"]
                    POD_PROD["🟢 toh-product-ms<br/>Replicas: 2-5<br/>CPU: 500m-1000m<br/>RAM: 512Mi-1Gi"]
                    POD_ACC["🟣 toh-account-ms<br/>Replicas: 3-8<br/>CPU: 500m-1500m<br/>RAM: 512Mi-1Gi"]
                end

                subgraph deploy_write ["Deployments Write-Heavy"]
                    POD_PAY["🔵 toh-payment-ms<br/>Replicas: 3-10<br/>CPU: 1000m-2000m<br/>RAM: 1Gi-2Gi"]
                    POD_CRED["🔴 toh-credit-ms<br/>Replicas: 2-6<br/>CPU: 1000m-2000m<br/>RAM: 1Gi-2Gi"]
                end

                subgraph deploy_mixed ["Deployments Mixtos"]
                    POD_CARD["🟠 toh-card-ms<br/>Replicas: 2-4<br/>CPU: 500m-1000m<br/>RAM: 512Mi-1Gi"]
                    POD_SEC["🟡 toh-security-ms<br/>Replicas: 3-8<br/>CPU: 500m-1500m<br/>RAM: 512Mi-1Gi"]
                end

                subgraph deploy_async ["Deployment Async"]
                    POD_NOTIF["⚪ toh-notification-ms<br/>Replicas: 2-4<br/>CPU: 500m-1000m<br/>RAM: 512Mi-1Gi"]
                end
            end
        end

        subgraph data ["Data Layer (Managed Services)"]
            MONGO_RS["🍃 MongoDB Atlas<br/><i>M30 Replica Set (3 nodos)<br/>Region: us-east1<br/>Encryption at rest</i>"]
            REDIS_CL["🔴 Memorystore Redis<br/><i>Cluster 6 nodos (3 primary + 3 replica)<br/>HA + Auto-failover<br/>32GB total</i>"]
        end

        subgraph messaging ["Messaging"]
            PUBSUB_T["☁️ Cloud Pub/Sub<br/><i>7+ topics<br/>Dead Letter Queue enabled<br/>Message retention: 7d</i>"]
        end

        subgraph core ["Core Services (existentes)"]
            CORE_SVC["🏛️ 9 Core Microservices<br/><i>us-core-customer<br/>us-core-account<br/>us-core-operation<br/>... (6 más)</i>"]
        end
    end

    CLIENT -->|"HTTPS"| APIGEE
    APIGEE --> POD_PROD & POD_ACC & POD_PAY & POD_CRED & POD_CARD & POD_SEC

    POD_PROD & POD_ACC & POD_PAY & POD_CRED & POD_CARD & POD_SEC --> MONGO_RS
    POD_NOTIF --> MONGO_RS
    POD_PROD & POD_ACC & POD_PAY & POD_CRED & POD_CARD & POD_SEC --> REDIS_CL

    POD_PAY & POD_CRED -->|"Publish"| PUBSUB_T
    PUBSUB_T -->|"Subscribe"| POD_NOTIF

    POD_PROD & POD_ACC & POD_PAY & POD_CRED & POD_CARD & POD_SEC --> CORE_SVC
    POD_NOTIF --> CORE_SVC

    style POD_PROD fill:#51cf66,stroke:#2f9e44,color:#fff
    style POD_PAY fill:#339af0,stroke:#1c7ed6,color:#fff
    style POD_ACC fill:#b197fc,stroke:#7950f2,color:#fff
    style POD_CARD fill:#ff922b,stroke:#e8590c,color:#fff
    style POD_CRED fill:#ff6b6b,stroke:#e03131,color:#fff
    style POD_SEC fill:#fcc419,stroke:#f59f00
    style POD_NOTIF fill:#dee2e6,stroke:#868e96
    style MONGO_RS fill:#00684a,stroke:#004d40,color:#fff
    style REDIS_CL fill:#ff6b6b,stroke:#e03131,color:#fff
```

---

### 9.7 Diagrama de Comunicación Inter-Servicios

> **Pregunta que responde:** ¿Qué servicio habla con qué servicio y cómo?

```mermaid
graph LR
    subgraph sync ["Comunicación Síncrona (HTTP/REST)"]
        MS1["🟢 product"] -->|"GET token"| MS6["🟡 security"]
        MS2["🔵 payment"] -->|"GET token"| MS6
        MS3["🟣 account"] -->|"GET token"| MS6
        MS4["🟠 card"] -->|"GET token"| MS6
        MS5["🔴 credit"] -->|"GET token"| MS6
        MS4 -->|"Validate OTP"| MS6
    end

    subgraph async ["Comunicación Asíncrona (PubSub)"]
        MS2 -->|"PaymentCompleted<br/>PaymentFailed"| PS["☁️ Pub/Sub"]
        MS5 -->|"CreditDisbursed<br/>CashAdvanceCompleted"| PS
        PS -->|"Subscribe"| MS7["⚪ notification"]
    end

    subgraph downstream ["Downstream (Core Services)"]
        MS1 -->|"HTTP"| CORE["🏛️ Core Services"]
        MS2 -->|"HTTP"| CORE
        MS3 -->|"HTTP"| CORE
        MS4 -->|"HTTP"| CORE
        MS5 -->|"HTTP"| CORE
        MS6 -->|"HTTP"| CORE
        MS7 -->|"HTTP"| CORE
    end

    style MS1 fill:#51cf66,stroke:#2f9e44,color:#fff
    style MS2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style MS3 fill:#b197fc,stroke:#7950f2,color:#fff
    style MS4 fill:#ff922b,stroke:#e8590c,color:#fff
    style MS5 fill:#ff6b6b,stroke:#e03131,color:#fff
    style MS6 fill:#fcc419,stroke:#f59f00
    style MS7 fill:#dee2e6,stroke:#868e96
    style PS fill:#51cf66,stroke:#2f9e44,color:#fff
```

**Reglas de comunicación:**
- **Entre MS del mismo sistema:** Sólo a través de `toh-auth-client` library (token acquisition) o PubSub (eventos)
- **Nunca HTTP directo** entre microservicios de negocio (evita acoplamiento temporal)
- **Downstream a Core Services:** Siempre HTTP/REST con Circuit Breaker + per-endpoint timeout
- **Eventos:** Fire-and-forget via PubSub con garantía at-least-once

---

### 9.8 Diagrama de Datos — MongoDB Collections por Servicio

```mermaid
graph TB
    subgraph "toh_product (MongoDB Database)"
        P1[("products_cache<br/><i>TTL index: 1h</i>")]
        P2[("campaigns_cache<br/><i>TTL index: 30min</i>")]
        P3[("banks_cache<br/><i>TTL index: 24h</i>")]
    end

    subgraph "toh_payment (MongoDB Database)"
        PAY1[("payment_transactions<br/><i>Indexes: transactionId (unique),<br/>userId+createdAt, status+createdAt</i>")]
        PAY2[("idempotency_keys<br/><i>TTL index: expiresAt (24h)<br/>Unique: key</i>")]
        PAY3[("outbox_events<br/><i>Change Stream source<br/>Index: published+createdAt</i>")]
    end

    subgraph "toh_account (MongoDB Database)"
        ACC1[("account_cache<br/><i>Statements, transactions<br/>TTL index: 30min</i>")]
    end

    subgraph "toh_card (MongoDB Database)"
        CARD1[("card_operations_log<br/><i>Audit trail<br/>Index: userId+createdAt</i>")]
    end

    subgraph "toh_credit (MongoDB Database)"
        CR1[("credit_transactions<br/><i>Same pattern as payment</i>")]
        CR2[("idempotency_keys<br/><i>TTL 24h</i>")]
        CR3[("outbox_events<br/><i>Change Stream source</i>")]
    end

    subgraph "toh_security (MongoDB Database)"
        SEC1[("pin_attempts<br/><i>TTL 24h auto-reset<br/>Max 3 attempts</i>")]
        SEC2[("otp_sessions<br/><i>TTL 5min auto-expire</i>")]
        SEC3[("auth_tokens<br/><i>TTL-based rotation</i>")]
    end

    subgraph "toh_notification (MongoDB Database)"
        NOT1[("notification_log<br/><i>Event audit trail</i>")]
        NOT2[("cashout_confirmations<br/><i>Disbursement tracking</i>")]
    end

    style PAY1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style PAY3 fill:#b197fc,stroke:#7950f2,color:#fff
    style CR1 fill:#ff6b6b,stroke:#e03131,color:#fff
    style CR3 fill:#b197fc,stroke:#7950f2,color:#fff
    style SEC1 fill:#fcc419,stroke:#f59f00
```

---

## 10. COMPARATIVA v1 vs v2

| Aspecto | v1 | v2 |
|---------|----|----|
| **Servicios target** | 4 (Product, Business, Auth, Integration) | **7** (Product, Payment, Account, Card, Credit, Security, Notification) |
| **Principio** | Consolidación agresiva | **SRP SOLID por bounded context** |
| **Base de datos** | MySQL | **MongoDB** (Change Streams, TTL indexes, document model) |
| **ext-foh** | Se migra como servicio | **Se absorbe en toh-notification-ms**, conexiones directas a core services |
| **Auth** | Servicio independiente | **Fusionado en toh-security-ms** (mismo bounded context: seguridad) |
| **Outbox pattern** | MySQL polling (1s latency) | **MongoDB Change Streams** (push, ~50ms latency) |
| **Timeouts** | Global por servicio | **Per-endpoint** con `@EndpointTimeout` annotation |
| **Reactividad** | Mixta (WebFlux + VThreads) | **Homogénea** (2 propuestas: full WebFlux O full VThreads) |
| **Framework** | Spring Boot 3.5 + Java 21 | **Spring Boot 4.0 + Java 25 LTS** |
| **Escalabilidad** | Vertical (pocos servicios grandes) | **Horizontal** (escalar solo el MS que lo necesita) |
| **Deploy independence** | Parcial (2 services comparten mucho) | **Total** (cada MS es independiente) |

---

## 10. TIMELINE v2 — MIGRACIÓN POR DOMINIO

```mermaid
gantt
    title Roadmap de Migración v2 (~34 semanas)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Phase 0 — Foundation
    Infra MongoDB + Redis Cluster         :f0, 2026-03-16, 14d
    Archetype Maven SB4 + shared libs     :f1, 2026-03-16, 14d

    section Phase 1 — Product + Account (read-heavy, bajo riesgo)
    toh-product-ms build                  :p1, after f0, 14d
    toh-account-ms build                  :a1, after f0, 21d
    Shadow + Cutover (product + account)  :c1, after a1, 14d
    Decommission 9 servicios read         :milestone, m1, after c1, 0d

    section Phase 2 — Security (cross-cutting)
    toh-security-ms build                 :s1, after c1, 14d
    toh-auth-client library               :s2, after c1, 7d
    Cutover auth + PIN + OTP              :c2, after s1, 7d
    Decommission auth + operations        :milestone, m2, after c2, 0d

    section Phase 3 — Payment + Credit (write-heavy, alto riesgo)
    toh-payment-ms build                  :pay1, after c2, 21d
    toh-credit-ms build                   :cr1, after c2, 21d
    toh-card-ms build                     :cd1, after c2, 14d
    Shadow + Cutover (payment)            :c3, after pay1, 14d
    Shadow + Cutover (credit + card)      :c4, after cr1, 14d
    Decommission cmd + payment + domain   :milestone, m3, after c4, 0d

    section Phase 4 — Notification (absorb ext-foh)
    toh-notification-ms build             :n1, after c4, 21d
    Cutover + Decommission ext-foh        :c5, after n1, 14d
    Decommission ext-foh                  :milestone, m4, after c5, 0d

    section Phase 5 — Cleanup
    Remove legacy repos + docs            :cl, after c5, 14d
```

---

## 11. REFERENCIAS DE ARQUITECTURA

| Patrón | Referencia | Uso en Tunki TOH v2 |
|--------|-----------|---------------------|
| **Microservices SRP** | Netflix, Spotify | Descomposición en 7 MS por bounded context |
| **Transactional Outbox** | Uber, Confluent | MongoDB Change Streams para event publishing |
| **Idempotency Key** | Stripe, MercadoPago | TTL index en MongoDB, header obligatorio en writes |
| **Distributed Lock** | Redis official docs | SETNX + TTL para prevent double-submit |
| **Circuit Breaker** | Netflix Hystrix → Resilience4j | Per-endpoint con `@EndpointTimeout` |
| **Multi-Level Cache** | Netflix EVCache | L1 Caffeine + L2 Redis Cluster |
| **Strangler Fig** | Martin Fowler | Migración incremental por dominio |
| **Database per Service** | Netflix, Amazon | MongoDB collection per MS |
| **Change Streams** | MongoDB official | Real-time event detection (vs polling) |
| **Virtual Threads** | Netflix (evaluating), Oracle | Java 25 structured concurrency |
| **API Versioning** | Spring Boot 4.0 native | Built-in API version management |

---

## DOCUMENTOS RELACIONADOS

| Documento | Versión | Ubicación |
|-----------|---------|-----------|
| Propuesta v1 (deprecated) | 1.0 | `docs/architecture/migration-proposal-toh.md` |
| Alto nivel v1 (deprecated) | 1.0 | `docs/architecture/migration-high-level.md` |
| Presentación LT | 1.0 | `docs/architecture/presentation-guide-lt.md` |
| **Propuesta v2 (este doc)** | **2.0** | `docs/architecture/migration-proposal-v2.md` |

Sources:
- [Spring Boot 4.0 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)
- [Spring Boot 4.0 Available Now](https://spring.io/blog/2025/11/20/spring-boot-4-0-0-available-now/)
- [Spring Boot 4 & Spring Framework 7 - Baeldung](https://www.baeldung.com/spring-boot-4-spring-framework-7)
- [Spring Boot 4 Key Features - Loiane](https://loiane.com/2025/08/spring-boot-4-spring-framework-7-key-features/)
