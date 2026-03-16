# us-ux-qry-toh-apigee — Query BFF Principal

> **Fecha:** 2026-03-10
> **Capa:** UX (BFF) | **Complejidad:** Muy Alta
> **Referencia:** [Guia Tecnica AS-IS](../../technical-guide-as-is.md) — Seccion 5.1.3

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-qry-toh-apigee-private` |
| **groupId** | `pe.indigital.tunki.ux` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | **No** (critico — ver Deuda Tecnica) |
| **Circuit Breaker** | No |
| **Base Path** | `/q-toh/v1`, `/q-toh/v0`, `/q-toh/v2` |
| **Foundation Lib** | `foundation-toh-spring-boot-httpclient` |
| **Exception Handler** | Modo UX |
| **Archivos Java** | 165 |
| **Controllers** | 15 (13 v1 + 1 v2 + 1 v0) |
| **Clases @Service** | 22+ |

---

## 2. Proposito y Contexto de Negocio

Es el **BFF central de consultas** (lectura) de toda la Tarjeta de Credito SIP. Es la **contraparte read-only** de us-ux-cmd-toh-apigee en el patron CQRS.

Concentra TODAS las consultas:
- **Transacciones** (movimientos del usuario)
- **Campanas activas** (banners de sub-productos en la vista principal)
- **Configuracion** de tarjeta (permisos)
- **Cuotas** (planes de pago activos)
- **Detalle de pagos** (confirmaciones)
- **Maxicash** (montos disponibles, seguro)
- **Diferimiento** (simulacion de aplazamiento)
- **Calificacion de cliente** (elegibilidad)
- **Bancos** (catalogo para pagos)

**Posicion en el User Journey:** Este servicio alimenta la **vista principal (home)** de la tarjeta SIP. Cuando el usuario abre su tarjeta, se invocan `transactions`, `campaigns` y `config`. Los **banners de campanas** son el trigger para navegar a los sub-productos.

---

## 3. Arquitectura Interna

### 3.1 Estructura de Paquetes

```
pe.indigital.tunki.ux/
├── config/
│   ├── foundation/           # Configuracion Foundation lib
│   ├── interceptor/          # HTTP interceptors
│   ├── properties/           # @ConfigurationProperties
│   └── web/                  # Web config
├── controller/               # 15 controllers (flat, sin subdirectorios v0/v1)
│   ├── BankController.java
│   ├── CampaignController.java
│   ├── CampaignV2Controller.java
│   ├── CardReviewController.java
│   ├── CheckCardConfigController.java
│   ├── CustomerController.java
│   ├── DeferController.java
│   ├── InstallmentPlanController.java
│   ├── MaxiCashController.java
│   ├── PaymentController.java
│   ├── QuotaController.java
│   ├── TransactionController.java
│   └── V0Controller.java           # Todos los endpoints legacy en 1 controller
├── domain/                   # Modelos de negocio por feature
│   ├── bank/
│   ├── campaign/
│   ├── card_review/
│   ├── config/
│   ├── customer/
│   ├── defer/
│   ├── installment/
│   ├── maxicash/
│   ├── payment/
│   ├── quota/
│   └── transaction/
├── repositories/
│   ├── domain/               # Interfaces de repo por core service
│   └── impl/                 # Implementaciones
├── services/
│   ├── impl/                 # 22+ ServiceImpl classes
│   └── parser/               # Parsers de transformacion
└── utils/
```

### 3.2 Clases Clave

| Clase | Responsabilidad |
|-------|----------------|
| `TransactionServiceImpl` | Consulta de movimientos/transacciones del usuario |
| `CampaignServiceImpl` | Campanas activas (banners de sub-productos) |
| `CampaignV2ServiceImpl` | Campanas con version gating (filtro por version de app) |
| `CampaignsByAppVersionService` | Logica de filtrado de campanas por `since-version` |
| `MaxicashServiceImpl` | Montos disponibles + info de seguro Maxicash |
| `InstallmentPlanServiceImpl` | Planes de cuotas activos |
| `CheckCardConfigServiceImpl` | Configuracion/permisos de la tarjeta |
| `DeferServiceImpl` | Simulacion de diferimiento |
| `V0ServiceImpl` | Passthrough legacy (sin transformacion) |

---

## 4. Diagrama de Flujo en el Ecosistema

```mermaid
graph LR
    subgraph "us-ux-qry-toh: Hub de Lectura → Fragmentacion v3"
        T["GET /transactions"] --> PROD["🟠 ux-product"]
        CAM["GET /campaigns"] --> PROD
        BNK["GET /bank"] --> PROD
        CUST["GET /customer"] --> PROD
        CFG["GET /config"] --> CONF["🟠 ux-card-config"]
        INST["GET /installment-plans"] --> CUOTAS["🔵 ux-installments"]
        MAXI["GET /available-amounts"] --> MX["🟣 ux-maxicash"]
        DEF["GET /simulation"] --> DF["🟣 ux-defer"]
    end

    style PROD fill:#ff922b,color:#fff
    style CONF fill:#ff922b,color:#fff
    style CUOTAS fill:#339af0,color:#fff
    style MX fill:#b197fc,color:#fff
    style DF fill:#b197fc,color:#fff
```

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant QRY as us-ux-qry-toh
    participant Found as Foundation Lib
    participant GWAuth as gw-auth-foh
    participant Redis as Redis
    participant CoreCust as us-core-customer
    participant GWQry as gw-qry-toh
    participant FOH as FOH API

    Note over App,FOH: Usuario abre vista de Tarjeta SIP
    App->>QRY: GET /q-toh/v1/transactions
    App->>QRY: GET /q-toh/v1/campaigns
    App->>QRY: GET /q-toh/v1/config

    QRY->>Found: SipCardExecutor.execute()
    Found->>Redis: GET foh_token (cache hit)
    Found->>CoreCust: GET customer data

    QRY->>GWQry: GET gateway queries (hop 3)
    GWQry->>FOH: GET data (hop 4)
    FOH-->>GWQry: Raw data
    GWQry-->>QRY: SIMPLE format
    QRY-->>App: UX format (transformado)

    Note over App,FOH: 4 hops | Read-heavy | Sin VT!
```

---

## 5. Endpoints REST

### 5.1 Endpoints v1 (`/q-toh/v1`) — 14 endpoints

| Metodo | Path | Controller | Feature SIP | MS TO-BE v3 |
|--------|------|-----------|-------------|-------------|
| GET | `/transactions` | Transaction | #01 | `pd-sip-toh-home` |
| GET | `/quota` | Quota | #12 | `bs-sip-toh-installments` |
| GET | `/payment-detail` | Payment | #09 | `bs-sip-toh-payments` |
| GET | `/customer` | Customer | #05 | `bs-sip-toh-card-cvv-data` |
| GET | `/customer/validation` | Customer | #05 | `bs-sip-toh-card-cvv-data` |
| GET | `/installment-plans` | InstallmentPlan | #12 | `bs-sip-toh-installments` |
| GET | `/config` | CheckCardConfig | #03 | `bs-sip-toh-card-config` |
| GET | `/campaigns` | Campaign | #01 | `pd-sip-toh-home` |
| GET | `/campaign-amounts` | Campaign | #01 | `pd-sip-toh-home` |
| GET | `/available-amounts` | Maxicash | #15 | `product-sip-toh-cash-advance` |
| GET | `/insurance-information` | Maxicash | #15 | `product-sip-toh-cash-advance` |
| GET | `/bank` | Bank | #09 | `pd-sip-toh-home` |
| GET | `/review-card` | CardReview | #01 | `pd-sip-toh-home` |
| GET | `/simulation` | Defer | #13 | `product-sip-toh-defer` |

### 5.2 Endpoints v2 (`/q-toh/v2`) — 2 endpoints

| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| GET | `/campaigns` | CampaignV2 | Campanas filtradas por version de app |
| GET | `/campaigns/{code}/details` | CampaignV2 | Detalle de campana especifica |

### 5.3 Endpoints v0 (`/q-toh/v0`) — 5 endpoints LEGACY

| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| GET | `/config` | V0 | Config raw (passthrough) |
| GET | `/installment-plans` | V0 | Planes cuotas raw |
| GET | `/payment-detail` | V0 | Detalle pago raw |
| GET | `/transactions` | V0 | Transacciones raw |
| GET | `/review-card` | V0 | Revision tarjeta raw |

> **Total: 21 endpoints** (14 v1 + 2 v2 + 5 v0 legacy)

---

## 6. Dependencias Maven

| Dependencia | Proposito |
|-------------|-----------|
| `foundation-toh-spring-boot-httpclient` | HTTP client con sesion FOH (SipCardExecutor) |
| `exception-handler` | Manejo estandar de errores (modo UX) |
| `spring-boot-starter-web` | REST API |
| `spring-boot-starter-actuator` | Health + Prometheus |
| `micrometer-registry-prometheus` | Metricas |

---

## 7. Integraciones

| Servicio Destino | URL (dev) | Timeout | Proposito |
|-----------------|-----------|---------|-----------|
| `us-gateway-qry-toh-apigee-private` | :8080 | 100s | Proxy de consultas → FOH |
| `us-gateway-auth-foh` | :8080 | 100s | Autenticacion OAuth2 (via Foundation) |
| `us-core-customer-service` | :8080 | 100s | Datos del cliente (via Foundation) |

**Upstream:** Apigee API Gateway

---

## 8. Configuracion

```yaml
# Configuracion relevante
foundation:
  redis:
    ttl: 250                   # Token FOH cache
  httpclient:
    ttl: 5                     # Foundation HTTP TTL

# UI/Frontend config (Firebase Storage)
app:
  card-images:                 # SVGs de tarjetas por tipo
    sip-cero-front, credito-sip-front, mastercard-front, visa-front...
  campaign-banners:
    linea-credito, credito-efectivo, maxicash, diferimiento
  campaign-version-gating:     # Campanas filtradas por version
    since-version: "3.25.0"    # Ejemplo: solo app >= 3.25.0
  colors:
    red: "#FF7A7A"             # Transacciones negativas
    green: "#1CCF78"           # Transacciones positivas
  time-restriction: "08:00-19:35"

exception-handler:
  response-type: UX
```

---

## 9. Patrones y Librerias

### 9.1 Foundation Lib + SipCardExecutor
Mismo patron que us-ux-cmd-toh: auth automatica + resolucion de customer por request.

### 9.2 Campaign Version Gating
Patron unico de este servicio: filtra campanas segun la version de la app del usuario. Permite lanzar campanas gradualmente a usuarios con versiones nuevas.

### 9.3 V0Controller Pattern
Un unico controller (`V0Controller`) consolida todos los endpoints legacy como passthrough sin transformacion de datos UX.

---

## 10. Mapeo a Migracion v3

### 10.1 Fragmentacion en 5 Microservicios

```mermaid
graph TB
    QRY["us-ux-qry-toh-apigee<br/><b>21 endpoints | 8 features</b>"]

    subgraph producto ["🟠 Producto (2 MS)"]
        P1["ux-product<br/>transactions, campaigns, bank,<br/>review-card, campaign-amounts → 7 ep"]
        P2["ux-card-config<br/>config → 1 ep"]
    end

    subgraph negocio ["🔵 Negocio (1 MS)"]
        B1["ux-installments<br/>installment-plans, quota → 2 ep"]
    end

    subgraph subproducto ["🟣 Sub-Producto (2 MS)"]
        S1["ux-maxicash<br/>available-amounts, insurance → 2 ep"]
        S2["ux-defer<br/>simulation → 1 ep"]
    end

    QRY -->|"7 endpoints"| P1
    QRY -->|"1 endpoint"| P2
    QRY -->|"2 endpoints"| B1
    QRY -->|"2 endpoints"| S1
    QRY -->|"1 endpoint"| S2

    style QRY fill:#ff6b6b,stroke:#e03131,color:#fff
    style P1 fill:#ff922b,stroke:#e8590c,color:#fff
    style P2 fill:#ff922b,stroke:#e8590c,color:#fff
    style B1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style S1 fill:#b197fc,stroke:#7950f2,color:#fff
    style S2 fill:#b197fc,stroke:#7950f2,color:#fff
```

### 10.2 Que se Elimina
- **5 endpoints v0** legacy (migrados a v1)
- **Capa Gateway** (us-gateway-qry-toh): cada MS integra directo
- **CQRS fisico**: no se separa lectura/escritura en servicios distintos
- **Campaign version gating**: migra a `pd-sip-toh-home` con cache Caffeine L1

---

## 11. Deuda Tecnica y Observaciones

| # | Hallazgo | Severidad | Impacto |
|---|----------|-----------|---------|
| 1 | **Sin Virtual Threads en servicio read-heavy** | Critica | 165 archivos Java, alto I/O wait, platform threads se bloquean |
| 2 | **Sin circuit breaker** | Alta | FOH lento bloquea todo el servicio |
| 3 | **5 endpoints v0 legacy** | Media | Duplicacion sin transformacion |
| 4 | **Campaign config hardcodeada** | Media | Version gating, colores, images en properties |
| 5 | **Time restriction en config** | Baja | 08:00-19:35 hardcodeado, no dinamico |

**Metricas de complejidad:**

| Metrica | Valor |
|---------|-------|
| Controllers | 15 |
| Clases @Service | 22+ |
| Endpoints totales | 21 (14+2+5) |
| Archivos Java | 165 |
| Integraciones | 3 (gateway qry + auth + customer) |
| Complejidad | **Muy Alta** |

---

## 12. Referencias

| Documento | Enlace |
|-----------|--------|
| Guia Tecnica AS-IS | [technical-guide-as-is.md](../../technical-guide-as-is.md) — Seccion 5.1.3 |
| Propuesta Migracion v3 | [migration-proposal-v3.md](../../migration-proposal-v3.md) |
| Gateway Query (downstream) | [us-gateway-qry-toh.md](../gateway/us-gateway-qry-toh.md) |
| Command BFF (contraparte CQRS) | [us-ux-cmd-toh-apigee.md](us-ux-cmd-toh-apigee.md) |
| Gateway Auth (transversal) | [us-gateway-auth-foh.md](../gateway/us-gateway-auth-foh.md) |
