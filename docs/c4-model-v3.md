# Modelo C4 — Arquitectura Tunki TOH v3.4
## 5 Niveles de Visualizacion Arquitectonica

**Fecha:** 2026-03-12 | **Version:** 1.1
**Referencia:** [`migration-proposal-v3.md`](migration-proposal-v3.md) (v3.4)
**Notacion:** C4 Model (Simon Brown) adaptado con Mermaid

---

## Indice

1. [Level 1: System Context](#1-level-1-system-context)
2. [Level 2: Container (15 MS)](#2-level-2-container-15-ms)
3. [Level 3: Component (bs-sip-toh-payments)](#3-level-3-component-bs-sip-toh-payments)
4. [Level 4: Code (PaymentService)](#4-level-4-code-paymentservice)
5. [Level 5: Deployment (GCP/K8s)](#5-level-5-deployment-gcpk8s)

---

## 1. LEVEL 1: SYSTEM CONTEXT

> Vista mas amplia del sistema. Muestra Tunki TOH como caja negra y sus interacciones externas.

```mermaid
graph TB
    subgraph external ["Actores Externos"]
        USER["👤 Usuario Final<br/><i>App SIP (iOS/Android)</i>"]
        OPS["👨‍💼 Operador Interno<br/><i>Backoffice (futuro)</i>"]
    end

    subgraph tunki ["🏗️ Tunki TOH Platform"]
        SYSTEM["Tunki TOH<br/>v3.4<br/><br/><i>15 Microservicios<br/>~70 endpoints<br/>3 capas (Journey, Producto,<br/>Negocio)</i>"]
    end

    subgraph external_systems ["Sistemas Externos"]
        FOH["🏦 FOH Core Banking<br/><i>Sistema core de<br/>Financiera OH<br/>(9 core services)</i>"]
        APIGEE["🌐 Apigee<br/><i>API Gateway<br/>Rate Limiting, Auth,<br/>Routing perimetral</i>"]
        NOTIF_EXT["📱 Canal de Notificaciones<br/><i>SMS, Email, Push<br/>(via us-component-notification)</i>"]
    end

    USER -->|"HTTPS/REST<br/>Consultas, Pagos,<br/>Operaciones"| APIGEE
    OPS -.->|"(futuro)"| APIGEE
    APIGEE -->|"HTTPS/REST<br/>Routing"| SYSTEM
    SYSTEM -->|"HTTPS/REST<br/>Transacciones financieras,<br/>Consultas de datos,<br/>OTP"| FOH
    SYSTEM -->|"Confirmaciones<br/>SMS/Email"| NOTIF_EXT

    style SYSTEM fill:#339af0,stroke:#1c7ed6,color:#fff
    style FOH fill:#748ffc,stroke:#4c6ef5,color:#fff
    style APIGEE fill:#fcc419,stroke:#f59f00,color:#000
```

### Descripcion de relaciones

| Origen | Destino | Protocolo | Proposito |
|--------|---------|-----------|-----------|
| Usuario | Apigee | HTTPS/REST | Todas las interacciones de la app |
| Apigee | Tunki TOH | HTTPS/REST | Routing a MS, rate limiting, auth perimetral |
| Tunki TOH | FOH Core Bank | HTTPS/REST | 9 core services: customer, account, operation, user, worker, commerce, notification, cache |
| Tunki TOH | Notificaciones | Via core service | SMS/email de confirmacion (pagos, activacion, sub-productos) |

---

## 2. LEVEL 2: CONTAINER (15 Microservicios)

> Descompone el sistema en sus contenedores (microservicios, bases de datos, caches, messaging).

#### Request Flow — Routing entre contenedores

```mermaid
graph TB
    APP["📱 App SIP"] --> APIGEE["🌐 Apigee"]
    APIGEE --> DISP

    subgraph tunki ["🏗️ Tunki TOH Platform"]

        subgraph journey ["🟡 JOURNEY"]
            DISP["<b>jn-sip-toh-dispatcher</b><br/><i>WebFlux · Channel-Aware</i><br/>2 ep"]
        end

        subgraph product ["🟠 PRODUCTO (8 MS — SB 4.0 + Virtual Threads)"]
            direction LR
            subgraph prod_core ["Producto"]
                HOME["<b>home</b><br/><i>Catalogo, movimientos</i><br/>6 ep"]
                EECC["<b>eecc</b><br/><i>Estados de cuenta</i><br/>8 ep"]
                CAMP["<b>campaigns</b><br/><i>Campanas (READ)</i><br/>5 ep"]
                INST["<b>installments</b><br/><i>Pase a cuotas</i><br/>8 ep"]
            end
            subgraph prod_sub ["Sub-Producto"]
                CC["<b>cash-credit</b><br/>6 ep"]
                CA["<b>cash-advance</b><br/>3 ep"]
                DF["<b>defer</b><br/>5 ep"]
                CL["<b>credit-line</b><br/>3 ep"]
            end
        end

        subgraph business ["🔵 NEGOCIO (6 MS — SB 4.0 + Virtual Threads)"]
            direction LR
            PAY["<b>payments</b><br/><i>Pagos debito/ahorramas</i><br/>6 ep"]
            PREQ["<b>product-requests</b><br/><i>OTP centralizado</i><br/>5 ep"]
            ACT["<b>activation</b><br/>4 ep"]
            PIN["<b>card-change-pin</b><br/>2 ep"]
            CFG["<b>card-config</b><br/>3 ep"]
            CVV["<b>card-cvv-data</b><br/><i>PCI-DSS</i><br/>4 ep"]
        end

    end

    DISP --> HOME & EECC & CAMP & INST
    DISP -->|"Simulations (directo)"| CC & CA & DF & CL
    DISP --> PAY & PREQ & ACT & PIN & CFG & CVV

    CAMP -.->|"Navegacion<br/>(gateway READ)"| CC & CA & DF & CL
    PREQ ==>|"Ejecutar post-OTP<br/>(WRITE)"| CC & CA & DF & CL

    style DISP fill:#fcc419,stroke:#f59f00,color:#000
    style HOME fill:#ff922b,stroke:#e8590c,color:#fff
    style EECC fill:#ff922b,stroke:#e8590c,color:#fff
    style CAMP fill:#ff922b,stroke:#e8590c,color:#fff
    style INST fill:#ff922b,stroke:#e8590c,color:#fff
    style CC fill:#e8590c,stroke:#c92a2a,color:#fff
    style CA fill:#e8590c,stroke:#c92a2a,color:#fff
    style DF fill:#e8590c,stroke:#c92a2a,color:#fff
    style CL fill:#e8590c,stroke:#c92a2a,color:#fff
    style PAY fill:#339af0,stroke:#1c7ed6,color:#fff
    style PREQ fill:#339af0,stroke:#1c7ed6,color:#fff
    style ACT fill:#339af0,stroke:#1c7ed6,color:#fff
    style PIN fill:#339af0,stroke:#1c7ed6,color:#fff
    style CFG fill:#339af0,stroke:#1c7ed6,color:#fff
    style CVV fill:#339af0,stroke:#1c7ed6,color:#fff
```

> **Leyenda:** 🟠 naranja claro = Producto (`pd-sip-toh-*`), 🟠 naranja oscuro = Sub-Producto (`pd-sip-toh-*`), 🔵 azul = Negocio (`bs-sip-toh-*`)
> **Linea punteada (-.->):** Navegacion — `campaigns` actua como gateway READ a sub-productos (elegibilidad, info).
> **Linea gruesa (==>):** Ejecucion OTP — `product-requests` delega ejecucion post-OTP a sub-productos (WRITE).
> **Stack comun:** Todos los MS (excepto dispatcher) usan SB 4.0 + Virtual Threads.

#### Data Flow — Infraestructura compartida

```mermaid
graph LR
    subgraph capas ["15 Microservicios"]
        PD["🟠 8 Producto"]
        BS["🔵 6 Negocio"]
    end

    MONGO[("🍃 MongoDB 7.x<br/>Replica Set · 14 dbs")]
    REDIS[("🔴 Redis Cluster 7.x<br/>6 nodos · Cache L2 + Locks")]
    PUBSUB["☁️ GCP Pub/Sub<br/>Domain Events (Outbox)"]
    CS["🏛️ FOH Core Services<br/>8 servicios"]

    PD -->|"DB propia por MS"| MONGO
    BS -->|"DB propia por MS"| MONGO

    PD -->|"Cache L1+L2"| REDIS
    BS -->|"Locks + Cache"| REDIS

    PD -->|"Change Streams<br/>(cash-credit, cash-advance)"| PUBSUB
    BS -->|"Change Streams<br/>(payments)"| PUBSUB

    PD --> CS
    BS --> CS

    style MONGO fill:#00684a,stroke:#004d40,color:#fff
    style REDIS fill:#ff6b6b,stroke:#e03131,color:#fff
    style PD fill:#ff922b,stroke:#e8590c,color:#fff
    style BS fill:#339af0,stroke:#1c7ed6,color:#fff
```

> **Nota:** `jn-sip-toh-dispatcher` no tiene DB, cache ni conexion a Core Services — solo routing.

### Inventario de Contenedores

| Contenedor | Tipo | Tecnologia | Replicas Prod | DB |
|-----------|------|-----------|---------------|-----|
| jn-sip-toh-dispatcher | MS (Journey) | SB 4.0 + WebFlux | 2-5 | — |
| pd-sip-toh-home | MS (Producto) | SB 4.0 + VT | 3-10 | sip_home |
| pd-sip-toh-eecc | MS (Producto) | SB 4.0 + VT | 2-6 | sip_eecc |
| pd-sip-toh-campaigns | MS (Producto) | SB 4.0 + VT | 3-10 | sip_campaigns |
| pd-sip-toh-installments | MS (Producto) | SB 4.0 + VT | 2-6 | sip_installments |
| pd-sip-toh-cash-credit | MS (Sub-Prod) | SB 4.0 + VT | 2-6 | sip_cash_credit |
| pd-sip-toh-cash-advance | MS (Sub-Prod) | SB 4.0 + VT | 2-4 | sip_cash_advance |
| pd-sip-toh-defer | MS (Sub-Prod) | SB 4.0 + VT | 2-4 | sip_defer |
| pd-sip-toh-credit-line | MS (Sub-Prod) | SB 4.0 + VT | 2-4 | sip_credit_line |
| bs-sip-toh-payments | MS (Negocio) | SB 4.0 + VT | 3-8 | sip_payments |
| bs-sip-toh-product-requests | MS (Negocio) | SB 4.0 + VT | 2-6 | sip_product_requests |
| bs-sip-toh-activation | MS (Negocio) | SB 4.0 + VT | 2-4 | sip_activation |
| bs-sip-toh-card-change-pin | MS (Negocio) | SB 4.0 + VT | 2-4 | sip_card_pin |
| bs-sip-toh-card-config | MS (Negocio) | SB 4.0 + VT | 2-4 | sip_card_config |
| bs-sip-toh-card-cvv-data | MS (Negocio) | SB 4.0 + VT | 2-4 | sip_card_cvv |
| MongoDB 7.x | Database | Replica Set (3 nodos) | — | 14 dbs |
| Redis Cluster 7.x | Cache + Locks | 6 nodos (3 master + 3 replica) | — | — |
| GCP Pub/Sub | Messaging | Managed service | — | — |

---

## 3. LEVEL 3: COMPONENT — `bs-sip-toh-payments`

> Descompone el MS mas critico (payments) en sus componentes internos: controllers, services, clients, patterns.

Se elige `bs-sip-toh-payments` porque:
- Es el MS mas critico del ecosistema (pagos financieros)
- Implementa todos los patrones clave: idempotency, distributed lock, outbox, OTP, multi-source payment
- Sirve como referencia para los demas MS de capa Negocio

```mermaid
graph TB
    subgraph external ["Externos"]
        APP["📱 App SIP"] --> APIGEE["🌐 Apigee"]
    end

    subgraph payments ["🔵 bs-sip-toh-payments"]

        subgraph api ["📥 API Layer"]
            direction LR
            CTRL_PAY["PaymentControllers<br/><i>POST /debit-card<br/>POST /ahorramas<br/>POST /external-debit</i>"]
            CTRL_QUERY["QueryControllers<br/><i>GET /accounts<br/>GET /confirmations/{id}<br/>POST /validations/next-step</i>"]
        end

        subgraph patterns ["🔧 Cross-Cutting"]
            direction LR
            IDEMP["IdempotencyFilter<br/><i>X-Idempotency-Key · TTL 24h</i>"]
            LOCK["DistributedLock<br/><i>Redis SETNX · TTL 30s</i>"]
            TIMEOUT["@EndpointTimeout<br/><i>Tier 3: 10s / Tier 2: 5s</i>"]
        end

        subgraph service ["⚙️ Service Layer"]
            PAY_SVC["PaymentService<br/><i>validar → lock → OTP<br/>→ ejecutar → persist → notify</i>"]
            VAL_SVC["ValidationService"]
            ACC_SVC["AccountService"]
        end

        subgraph clients ["🔗 Core Service Clients"]
            direction LR
            CORE_ACC["CoreAccountClient<br/><i>→ us-core-account</i>"]
            CORE_OPS["CoreOperationClient<br/><i>→ us-core-operation</i>"]
            CORE_USER["CoreUserClient<br/><i>→ us-core-user (OTP)</i>"]
            CORE_NOTIF["NotificationClient<br/><i>→ us-component-notification</i>"]
        end

        subgraph persistence ["💾 Persistence"]
            direction LR
            MONGO_REPO["PaymentRepository<br/><i>payment_transactions<br/>idempotency_keys</i>"]
            OUTBOX_REPO["OutboxRepository<br/><i>outbox_events<br/>→ Change Stream → Pub/Sub</i>"]
        end

    end

    subgraph infra ["Infraestructura"]
        direction LR
        MONGO[("🍃 sip_payments")]
        REDIS[("🔴 Redis Cluster")]
        PUBSUB["☁️ GCP Pub/Sub"]
    end

    subgraph core_ext ["🏛️ Core Services"]
        direction LR
        CS_ACC["us-core-account"]
        CS_OPS["us-core-operation"]
        CS_USER["us-core-user"]
        CS_NOTIF["us-component-notification"]
    end

    APIGEE --> CTRL_PAY & CTRL_QUERY

    CTRL_PAY --> IDEMP --> LOCK --> PAY_SVC
    CTRL_QUERY --> VAL_SVC & ACC_SVC

    PAY_SVC --> CORE_ACC & CORE_OPS & CORE_USER & CORE_NOTIF
    VAL_SVC --> CORE_ACC
    ACC_SVC --> CORE_ACC

    CORE_ACC -->|"CB"| CS_ACC
    CORE_OPS -->|"CB"| CS_OPS
    CORE_USER --> CS_USER
    CORE_NOTIF --> CS_NOTIF

    PAY_SVC --> MONGO_REPO & OUTBOX_REPO
    LOCK --> REDIS
    MONGO_REPO & OUTBOX_REPO --> MONGO
    MONGO -->|"Change Stream"| PUBSUB

    style payments fill:#d0ebff,stroke:#339af0
    style PAY_SVC fill:#339af0,stroke:#1c7ed6,color:#fff
    style IDEMP fill:#51cf66,stroke:#2f9e44,color:#fff
    style LOCK fill:#fcc419,stroke:#f59f00,color:#000
```

> **Nota:** "CB" = CircuitBreaker (Resilience4j, failureRate: 50%, waitDuration: 30s) aplicado per-client a core services criticos.

### Inventario de Componentes

| Componente | Tipo | Responsabilidad |
|-----------|------|----------------|
| `DebitCardPaymentController` | REST Controller | Endpoint POST /debit-card |
| `AhorramasPaymentController` | REST Controller | Endpoint POST /ahorramas |
| `ExternalDebitController` | REST Controller | Endpoint POST /external-debit |
| `AccountsController` | REST Controller | Endpoint GET /accounts |
| `ValidationController` | REST Controller | Endpoint POST /validations/next-step |
| `ConfirmationController` | REST Controller | Endpoint GET /confirmations/{id} |
| `PaymentService` | Domain Service | Orquesta flujo completo de pago |
| `ValidationService` | Domain Service | Validaciones pre-pago (deuda, saldo, proceso) |
| `AccountService` | Domain Service | Consulta cuentas disponibles |
| `IdempotencyFilter` | Cross-Cutting | Garantiza unicidad de transacciones (24h TTL) |
| `DistributedLockAspect` | Cross-Cutting | Lock por usuario (Redis SETNX, 30s TTL) |
| `@EndpointTimeout` | Cross-Cutting | Per-endpoint timeout annotation |
| `CircuitBreaker` | Cross-Cutting | Resilience4j per-client |
| `CoreAccountClient` | Integration | HTTP client → us-core-account |
| `CoreOperationClient` | Integration | HTTP client → us-core-operation |
| `CoreUserClient` | Integration | HTTP client → us-core-user (OTP) |
| `NotificationClient` | Integration | HTTP client → us-component-notification |
| `PaymentRepository` | Persistence | MongoDB: payment_transactions, idempotency_keys |
| `OutboxRepository` | Persistence | MongoDB: outbox_events → Change Stream |

---

## 4. LEVEL 4: CODE — `PaymentService`

> Descompone el componente central (PaymentService) mostrando la orquestacion interna del flujo de pago.

```mermaid
classDiagram
    class PaymentService {
        -CoreAccountClient accountClient
        -CoreOperationClient operationClient
        -CoreUserClient userClient
        -NotificationClient notificationClient
        -PaymentRepository paymentRepo
        -OutboxRepository outboxRepo
        -DistributedLockService lockService
        -IdempotencyService idempotencyService
        +executeDebitCardPayment(PaymentRequest) PaymentResponse
        +executeAhorramasPayment(PaymentRequest) PaymentResponse
        +executeExternalDebitPayment(PaymentRequest) PaymentResponse
        +getConfirmation(String orderNumber) ConfirmationResponse
        -orchestratePayment(PaymentRequest, PaymentType) PaymentResponse
        -validateOtp(String otpCode, String userId) void
        -persistTransaction(PaymentTransaction) void
        -publishOutboxEvent(DomainEvent) void
    }

    class PaymentRequest {
        +String userId
        +String accountId
        +BigDecimal amount
        +String currency
        +String otpCode
        +String idempotencyKey
        +PaymentType type
    }

    class PaymentResponse {
        +String transactionId
        +String orderNumber
        +BigDecimal amount
        +String status
        +LocalDateTime timestamp
    }

    class PaymentTransaction {
        +ObjectId id
        +String userId
        +String accountId
        +BigDecimal amount
        +PaymentType type
        +TransactionStatus status
        +LocalDateTime createdAt
        +String idempotencyKey
    }

    class DomainEvent {
        +ObjectId id
        +String eventType
        +String aggregateId
        +Map~String,Object~ payload
        +EventStatus status
        +LocalDateTime createdAt
    }

    class CoreAccountClient {
        +getAccounts(String userId) List~Account~
        +validatePayment(ValidationRequest) ValidationResult
        +executePayment(PaymentExecution) PaymentResult
    }

    class CoreUserClient {
        +generateOtp(String userId) OtpResponse
        +validateOtp(String userId, String code) boolean
    }

    class DistributedLockService {
        -RedisTemplate redisTemplate
        +acquireLock(String key, Duration ttl) boolean
        +releaseLock(String key) void
    }

    class IdempotencyService {
        -MongoTemplate mongoTemplate
        +checkAndStore(String key, Object response) Optional~Object~
        +isProcessed(String key) boolean
    }

    PaymentService --> CoreAccountClient : usa
    PaymentService --> CoreUserClient : usa
    PaymentService --> DistributedLockService : usa
    PaymentService --> IdempotencyService : usa
    PaymentService --> PaymentTransaction : persiste
    PaymentService --> DomainEvent : publica
    PaymentService ..> PaymentRequest : recibe
    PaymentService ..> PaymentResponse : retorna
```

### Flujo interno de `orchestratePayment()`

```mermaid
flowchart TD
    START([Request recibido]) --> IDEMP{Idempotency Key<br/>existe?}

    IDEMP -->|Si: procesado| RETURN_CACHED[Retornar respuesta cacheada]
    IDEMP -->|No: nuevo| LOCK[Acquire distributed lock<br/>lock:payment:{userId}]

    LOCK --> LOCK_OK{Lock<br/>adquirido?}
    LOCK_OK -->|No| ERROR_LOCK[429 — Pago en proceso]
    LOCK_OK -->|Si| VALIDATE_OTP[Validar OTP<br/>via CoreUserClient]

    VALIDATE_OTP --> OTP_OK{OTP<br/>valido?}
    OTP_OK -->|No| RELEASE_ERR[Release lock] --> ERROR_OTP[401 — OTP invalido]
    OTP_OK -->|Si| EXECUTE[Ejecutar pago<br/>via CoreAccountClient]

    EXECUTE --> EXEC_OK{Pago<br/>exitoso?}
    EXEC_OK -->|No| RELEASE_FAIL[Release lock] --> ERROR_PAY[500 — Error de pago]
    EXEC_OK -->|Si| PERSIST

    subgraph tx ["MongoDB ACID Transaction"]
        PERSIST[INSERT payment_transaction]
        PERSIST --> PERSIST_IDEMP[INSERT idempotency_key<br/>TTL 24h]
        PERSIST_IDEMP --> PERSIST_OUTBOX[INSERT outbox_event<br/>PaymentCompleted]
        PERSIST_OUTBOX --> COMMIT[COMMIT]
    end

    COMMIT --> RELEASE[Release distributed lock]
    RELEASE --> NOTIFY[Send notification<br/>via NotificationClient]
    NOTIFY --> RESPONSE([200 OK — PaymentResponse])

    style tx fill:#e8f5e9,stroke:#2e7d32
    style IDEMP fill:#fcc419,stroke:#f59f00,color:#000
    style LOCK fill:#ff922b,stroke:#e8590c,color:#fff
    style VALIDATE_OTP fill:#339af0,stroke:#1c7ed6,color:#fff
    style EXECUTE fill:#339af0,stroke:#1c7ed6,color:#fff
    style PERSIST fill:#00684a,stroke:#004d40,color:#fff
```

---

## 5. LEVEL 5: DEPLOYMENT (GCP / Kubernetes)

> Vista de despliegue en la infraestructura GCP con Kubernetes, mostrando como se distribuyen los 15 MS.

```mermaid
graph TB
    subgraph internet ["🌐 Internet"]
        USER["👤 Usuarios App SIP"]
    end

    subgraph gcp ["☁️ Google Cloud Platform"]

        APIGEE["Apigee API Gateway"]

        subgraph gke ["GKE Cluster (Kubernetes)"]

            subgraph ns_infra ["Namespace: sip-infra"]
                INGRESS["Ingress Controller"]
            end

            subgraph ns_journey ["Namespace: sip-journey"]
                DISP_D["dispatcher<br/><i>2-5 replicas</i>"]
            end

            subgraph ns_product ["Namespace: sip-product (8 MS)"]
                direction LR
                HOME_D["home<br/><i>3-10</i>"]
                EECC_D["eecc<br/><i>2-6</i>"]
                CAMP_D["campaigns<br/><i>3-10</i>"]
                INST_D["installments<br/><i>2-6</i>"]
                CC_D["cash-credit<br/><i>2-6</i>"]
                CA_D["cash-advance<br/><i>2-4</i>"]
                DF_D["defer<br/><i>2-4</i>"]
                CL_D["credit-line<br/><i>2-4</i>"]
            end

            subgraph ns_business ["Namespace: sip-business (6 MS)"]
                direction LR
                PAY_D["payments<br/><i>3-8</i>"]
                PREQ_D["product-requests<br/><i>2-6</i>"]
                ACT_D["activation<br/><i>2-4</i>"]
                PIN_D["card-change-pin<br/><i>2-4</i>"]
                CFG_D["card-config<br/><i>2-4</i>"]
                CVV_D["card-cvv-data<br/><i>2-4 (PCI)</i>"]
            end

        end

        subgraph data_layer ["Data Layer (Managed Services)"]
            direction LR
            MONGO_RS[("MongoDB Replica Set<br/><i>3 nodos · 14 dbs</i>")]
            REDIS_C[("Redis Cluster 7.x<br/><i>6 nodos</i>")]
            PUBSUB["GCP Pub/Sub"]
        end

        CORE["🏛️ Core Services (8)"]

    end

    USER --> APIGEE --> INGRESS --> DISP_D

    DISP_D --> ns_product
    DISP_D --> ns_business

    PREQ_D ==>|"post-OTP"| CC_D & CA_D & DF_D & CL_D

    style ns_journey fill:#fffde7,stroke:#fcc419
    style ns_product fill:#fff3e0,stroke:#ff922b
    style ns_business fill:#d0ebff,stroke:#339af0
    style MONGO_RS fill:#00684a,stroke:#004d40,color:#fff
    style REDIS_C fill:#ff6b6b,stroke:#e03131,color:#fff
```

> **Nota:** Labels muestran nombre corto + rango de replicas. Nombre completo: `pd-sip-toh-{nombre}` / `bs-sip-toh-{nombre}`. Ver tabla de recursos detallada abajo.
> **Conectividad implícita:** Todos los MS conectan a MongoDB (DB propia), Redis (cache/locks), y Core Services. Solo se muestran las conexiones de routing (dispatcher→namespaces) y la relacion clave OTP (product-requests→sub-productos).

### Configuracion de Recursos por Capa

| Namespace | MS | Min Replicas | Max Replicas | CPU Request | Memory Request | CPU Limit | Memory Limit |
|-----------|-----|------|------|------|------|------|------|
| sip-journey | dispatcher | 2 | 5 | 250m | 256Mi | 500m | 512Mi |
| sip-product | home | 3 | 10 | 500m | 512Mi | 1000m | 1Gi |
| sip-product | eecc | 2 | 6 | 500m | 512Mi | 1000m | 1Gi |
| sip-product | campaigns | 3 | 10 | 500m | 512Mi | 1000m | 1Gi |
| sip-product | installments | 2 | 6 | 500m | 512Mi | 1000m | 1Gi |
| sip-product | cash-credit | 2 | 6 | 500m | 512Mi | 1000m | 1Gi |
| sip-product | cash-advance | 2 | 4 | 250m | 256Mi | 500m | 512Mi |
| sip-product | defer | 2 | 4 | 250m | 256Mi | 500m | 512Mi |
| sip-product | credit-line | 2 | 4 | 250m | 256Mi | 500m | 512Mi |
| sip-business | payments | 3 | 8 | 1000m | 1Gi | 2000m | 2Gi |
| sip-business | product-requests | 2 | 6 | 500m | 512Mi | 1000m | 1Gi |
| sip-business | activation | 2 | 4 | 250m | 256Mi | 500m | 512Mi |
| sip-business | card-change-pin | 2 | 4 | 250m | 256Mi | 500m | 512Mi |
| sip-business | card-config | 2 | 4 | 250m | 256Mi | 500m | 512Mi |
| sip-business | card-cvv-data | 2 | 4 | 500m | 512Mi | 1000m | 1Gi |

### HPA (Horizontal Pod Autoscaler) por Capa

| Capa | Metrica de escalamiento | Threshold |
|------|------------------------|-----------|
| Journey | CPU utilization | 60% |
| Producto (incl. sub-productos) | CPU utilization + Request rate | 70% CPU, 500 rps |
| Negocio | CPU utilization + Latency p95 | 70% CPU, p95 > 2s |

### Network Policies

```yaml
# Ejemplo: sip-business puede comunicarse con sip-product (product-requests → sub-productos), core services y sip-infra
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sip-business-egress
  namespace: sip-business
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              name: sip-infra       # MongoDB, Redis
        - namespaceSelector:
            matchLabels:
              name: sip-product     # product-requests → sub-productos
        - namespaceSelector:
            matchLabels:
              name: core-services   # us-core-*
    - ports:
        - port: 443               # HTTPS a core services
        - port: 8080              # HTTP intra-cluster
        - port: 27017             # MongoDB
        - port: 6379              # Redis
```

### Seguridad por Zona (PCI)

```mermaid
graph TB
    subgraph pci_zone ["🔒 PCI-DSS Zone"]
        CVV_POD["bs-sip-toh-card-cvv-data<br/><i>Pod con:<br/>- PodSecurityPolicy strict<br/>- No volume mounts<br/>- Read-only filesystem<br/>- Non-root user</i>"]
        PIN_POD["bs-sip-toh-card-change-pin<br/><i>Pod con mismos controles PCI</i>"]
        MONGO_PCI[("sip_card_cvv<br/><i>MongoDB con:<br/>Encryption at-rest (KMIP)<br/>TLS 1.3<br/>Audit log habilitado</i>")]
    end

    subgraph standard_zone ["Standard Zone"]
        OTHER["Otros 13 MS<br/><i>Controles estandar</i>"]
    end

    CVV_POD --> MONGO_PCI
    PIN_POD --> MONGO_PCI

    style pci_zone fill:#fff0f0,stroke:#e03131
    style CVV_POD fill:#ff6b6b,stroke:#e03131,color:#fff
    style PIN_POD fill:#ff6b6b,stroke:#e03131,color:#fff
```

---

## 6. RESUMEN DE NIVELES C4

| Nivel | Vista | Pregunta que responde | Audiencia |
|-------|-------|----------------------|-----------|
| **L1: System Context** | Caja negra + entorno | "Que hace el sistema y con quien interactua?" | LT, Stakeholders, PM |
| **L2: Container** | 15 MS + infra | "Cuales son los componentes deployables?" | Architects, Tech Leads, DevOps |
| **L3: Component** | Internals de payments | "Como se estructura internamente un MS?" | Developers, Tech Lead |
| **L4: Code** | PaymentService class | "Como funciona la logica central?" | Developers (del equipo) |
| **L5: Deployment** | GKE + managed services | "Como se despliega en produccion?" | DevOps, SRE, Cloud Engineers |

---

> **Suite de Arquitectura Tunki TOH v3.4** — Ver [`as-is-repos/README.md`](as-is-repos/README.md) para el indice completo de documentacion.
