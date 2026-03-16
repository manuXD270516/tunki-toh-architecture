# Propuesta de Migracion Arquitectonica - Tunki TOH
## Documento de Alto Nivel con Justificacion Tecnica

**Fecha:** 2026-03-02 | **Version:** 1.0

> **NOTA (2026-03-12):** Este documento describe la vision inicial v1 (19→4 MS). La propuesta actual vigente es **v3.4 (18→15 MS)** con naming convention `{tipo}-sip-toh-{micro}`. Ver [`migration-proposal-v3.md`](migration-proposal-v3.md) para la version actualizada con 15 MS organizados en 3 capas: Journey (jn), Producto (pd), Negocio (bs).

---

## Indice

1. [Contexto y Problema](#1-contexto-y-problema)
2. [Solucion Propuesta](#2-solución-propuesta)
3. [Justificacion de Decisiones Tecnicas](#3-justificación-de-decisiones-técnicas)
4. [Patrones de Alta Concurrencia](#4-patrones-de-alta-concurrencia)
5. [Mapping de Servicios: Actual → Nuevo](#5-mapping-de-servicios-actual--nuevo)
6. [Timeline de Migracion](#6-timeline-de-migración)
7. [Comparativa Final](#7-comparativa-final)
8. [Resumen de Riesgos y Mitigacion](#8-resumen-de-riesgos-y-mitigación)
9. [Modelo C4 — Vistas Arquitectonicas](#9-modelo-c4--vistas-arquitectónicas)
10. [Guia Breve de Implementacion](#10-guía-breve-de-implementación)

---

## 1. CONTEXTO Y PROBLEMA

### 1.1 Situación Actual

El ecosistema Tunki TOH gestiona el ciclo de vida completo de la Tarjeta OH (tarjeta de crédito) a través de **19 microservicios activos** organizados en 3 capas que se comunican secuencialmente con el Core Bancario (FOH).

### 1.2 Diagrama AS-IS — Arquitectura Actual

```mermaid
graph TB
    subgraph "Cliente"
        APP[("App Móvil / Web")]
    end

    subgraph "API Gateway"
        APIGEE["Apigee<br/>Routing + Auth"]
    end

    subgraph "Capa UX - BFF (8 servicios)"
        UX_CMD["ux-cmd-toh-apigee<br/><i>Pagos, OTP, Config</i>"]
        UX_QRY["ux-qry-toh-apigee<br/><i>Campañas, Cliente, Movimientos</i>"]
        UX_EECC["ux-qry-toh-eecc<br/><i>Estados de Cuenta</i>"]
        UX_TOH["ux-toh<br/><i>Productos (MySQL+Redis)</i>"]
        UX_AH["ux-ahorroh<br/><i>Cuenta AhorroH</i>"]
        UX_PAY["ux-payment-toh<br/><i>Pagos OhPay/Ahorramas</i>"]
        UX_DET["ux-details-toh<br/><i>Datos de Tarjeta</i>"]
        UX_OPS["ux-operations-toh<br/><i>Cambio de PIN</i>"]
    end

    subgraph "Capa Gateway (6 servicios)"
        GW_CMD["gw-cmd-toh<br/><i>162 Java files</i>"]
        GW_QRY["gw-qry-toh<br/><i>155 Java files</i>"]
        GW_EECC["gw-qry-eecc<br/><i>67 Java files</i>"]
        GW_PROD["gw-qproducts<br/><i>32 Java files</i>"]
        GW_AH["gw-qry-ahorroh<br/><i>38 Java files</i>"]
        GW_AUTH["gw-auth-foh<br/><i>Tokens + OTP</i>"]
    end

    subgraph "Capa Domain (3 servicios)"
        DOM_PAY["domain-payment<br/><i>Pagos</i>"]
        DOM_DET["domain-details<br/><i>Datos Tarjeta</i>"]
        DOM_OPS["domain-operations<br/><i>PIN</i>"]
    end

    subgraph "Legacy"
        EXT_FOH["ext-foh<br/><i>Java 8 / SB 2.3</i><br/><i>11+ integraciones</i>"]
    end

    subgraph "Infraestructura"
        REDIS[("Redis<br/>Single Instances")]
        MYSQL[("MySQL<br/>Pool: max 10")]
        PUBSUB["GCP PubSub"]
    end

    FOH[("FOH Core Bank<br/>(Externo)")]

    APP --> APIGEE
    APIGEE --> UX_CMD & UX_QRY & UX_EECC & UX_TOH & UX_AH & UX_PAY & UX_DET & UX_OPS

    UX_CMD --> GW_CMD
    UX_CMD --> GW_AUTH
    UX_QRY --> GW_QRY
    UX_EECC --> GW_EECC
    UX_TOH --> GW_PROD
    UX_AH --> GW_AH
    UX_PAY --> DOM_PAY
    UX_DET --> DOM_DET
    UX_OPS --> DOM_OPS

    GW_CMD --> FOH
    GW_QRY --> FOH
    GW_EECC --> FOH
    GW_PROD --> FOH
    GW_AH --> FOH
    GW_AUTH --> FOH

    DOM_PAY --> FOH
    DOM_DET --> FOH
    DOM_OPS --> FOH

    EXT_FOH --> FOH
    EXT_FOH --> PUBSUB

    UX_TOH --> MYSQL
    UX_TOH --> REDIS
    GW_AUTH --> REDIS
    GW_PROD --> REDIS
    GW_QRY --> REDIS
    EXT_FOH --> REDIS

    style EXT_FOH fill:#ff6b6b,stroke:#c92a2a,color:#fff
    style UX_CMD fill:#ffd43b,stroke:#fab005
    style UX_PAY fill:#ffd43b,stroke:#fab005
    style REDIS fill:#e8e8e8,stroke:#868e96
    style MYSQL fill:#e8e8e8,stroke:#868e96
    style FOH fill:#748ffc,stroke:#4c6ef5,color:#fff
```

### 1.3 Problemas Identificados con Evidencia del Código

```mermaid
mindmap
  root((Problemas<br/>Identificados))
    Duplicación de Lógica
      ux-cmd-toh Y ux-payment-toh<br/>ambos implementan<br/>pagos OhPay/Ahorramas
      Mismos DTOs replicados<br/>en capas UX, GW y Domain
      3 capas para un<br/>solo request HTTP
    Fragilidad
      Solo 1 de 19 servicios<br/>tiene Circuit Breaker
      Timeouts de 100s<br/>en todas las llamadas a FOH
      SSL deshabilitado<br/>en varios gateways
      Sin idempotency<br/>en transacciones de pago
    Deuda Técnica
      ext-foh en Java 8<br/>Spring Boot 2.3 legacy
      3 variantes de HTTP Client<br/>Retrofit 2.5 / 3.0 / foundation-toh
      Versiones inconsistentes<br/>de libs foundation 3.17 a 3.18.10
      V0 endpoints legacy<br/>mantenidos sin deprecar
    Escalabilidad
      MySQL pool max 10 conexiones
      Redis single instance<br/>sin cluster
      Sin rate limiting<br/>en ninguna capa
      Pool HikariCP conservador<br/>idle 60s / max-life 3600s
    Observabilidad
      Solo MDC manual<br/>sin distributed tracing
      Sin métricas de<br/>cache hit ratio
      Sin load testing<br/>automatizado
```

---

## 2. SOLUCIÓN PROPUESTA

### 2.1 Visión de Alto Nivel

Consolidar 19 microservicios en **4 servicios** organizados por responsabilidad de negocio, con patrones de alta concurrencia y resiliencia.

### 2.2 Diagrama TO-BE — Arquitectura Target

```mermaid
graph TB
    subgraph "Cliente"
        APP[("App Móvil / Web<br/><i>Sin cambios en frontend</i>")]
    end

    subgraph "API Gateway"
        APIGEE["Apigee<br/>Rate Limiting · Auth · Routing<br/>Throttling · Canary Routing"]
    end

    subgraph "Microservicios Core"
        subgraph "PRODUCT MICROSERVICE"
            direction TB
            PROD_API["API Layer<br/>(WebFlux + Netty)"]
            PROD_DOMAIN["Domain Layer<br/>Product · Statements · Campaigns<br/>Card Details · Savings · Customer<br/>Transactions"]
            PROD_CACHE["Multi-Level Cache<br/>L1: Caffeine · L2: Redis Cluster"]
            PROD_API --> PROD_DOMAIN --> PROD_CACHE
        end

        subgraph "BUSINESS MICROSERVICE"
            direction TB
            BIZ_API["API Layer<br/>(WebMVC + Virtual Threads)"]
            BIZ_DOMAIN["Domain Layer<br/>Payment Orchestrator · Card Ops<br/>Cash Advance · Credit Line<br/>PIN Mgmt · Installments"]
            BIZ_INFRA["Infrastructure<br/>Idempotency · Dist. Lock<br/>Transactional Outbox"]
            BIZ_API --> BIZ_DOMAIN --> BIZ_INFRA
        end
    end

    subgraph "Servicios de Soporte"
        AUTH["Auth Service<br/>(gw-auth-foh optimizado)<br/>Token Cache · OTP"]
        INTEG["Integration Service<br/>(ext-foh migrado a Java 21)<br/>Notifications · CashOut"]
    end

    subgraph "Infraestructura"
        REDIS_C[("Redis Cluster<br/>6 nodos (3M+3R)<br/>Cache · Locks · Sessions")]
        MYSQL_O[("MySQL<br/>Pool: 50 conex.<br/>Idempotency · Audit Log<br/>Outbox Events")]
        PUBSUB_N["GCP PubSub<br/>Event Bus"]
        OTEL["OpenTelemetry<br/>Tracing · Metrics · Logs"]
    end

    FOH[("FOH Core Bank<br/>(Externo)")]

    APP --> APIGEE
    APIGEE -->|"Queries"| PROD_API
    APIGEE -->|"Commands"| BIZ_API
    APIGEE -->|"Auth"| AUTH

    PROD_CACHE --> REDIS_C
    PROD_DOMAIN -->|"Anti-Corruption Layer<br/>Circuit Breaker · Retry<br/>Bulkhead · Timeout 5-15s"| FOH
    PROD_DOMAIN --> AUTH

    BIZ_INFRA --> REDIS_C
    BIZ_INFRA --> MYSQL_O
    BIZ_DOMAIN -->|"Anti-Corruption Layer<br/>Circuit Breaker · Retry<br/>Idempotency · Encryption"| FOH
    BIZ_DOMAIN --> AUTH
    BIZ_INFRA -->|"Outbox Pattern"| PUBSUB_N

    AUTH --> REDIS_C
    AUTH --> FOH

    PUBSUB_N --> INTEG
    INTEG --> FOH

    PROD_API -.-> OTEL
    BIZ_API -.-> OTEL
    AUTH -.-> OTEL
    INTEG -.-> OTEL

    style PROD_API fill:#51cf66,stroke:#2f9e44,color:#fff
    style BIZ_API fill:#339af0,stroke:#1c7ed6,color:#fff
    style AUTH fill:#fcc419,stroke:#f59f00
    style INTEG fill:#ff922b,stroke:#e8590c,color:#fff
    style FOH fill:#748ffc,stroke:#4c6ef5,color:#fff
    style REDIS_C fill:#e8e8e8,stroke:#868e96
    style MYSQL_O fill:#e8e8e8,stroke:#868e96
```

### 2.3 Bounded Contexts

```mermaid
graph LR
    subgraph "PRODUCT CONTEXT<br/>(Read-Heavy · Eventually Consistent)"
        P1["Product Catalog"]
        P2["Card Statements"]
        P3["Campaigns"]
        P4["Card Details"]
        P5["Savings Account"]
        P6["Customer Profile"]
        P7["Transaction History"]
    end

    subgraph "BUSINESS CONTEXT<br/>(Write-Heavy · Strongly Consistent)"
        B1["Payment<br/>Orchestrator"]
        B2["Card Operations"]
        B3["Cash Advance<br/>& Credit"]
        B4["Installment<br/>Plans"]
        B5["PIN Management"]
        B6["Credit Line"]
        B7["OTP<br/>Orchestration"]
    end

    subgraph "AUTH CONTEXT<br/>(Cross-Cutting)"
        A1["Token Mgmt"]
        A2["Session Mgmt"]
        A3["OTP Validation"]
    end

    subgraph "INTEGRATION CONTEXT<br/>(Event-Driven · Async)"
        I1["FOH Adapter"]
        I2["Notification Publisher"]
        I3["CashOut Processor"]
    end

    B1 -.->|"consulta"| P6
    B1 -.->|"auth"| A1
    B5 -.->|"valida"| A3
    B1 -->|"evento"| I2
    B3 -->|"evento"| I2

    style P1 fill:#d3f9d8,stroke:#2f9e44
    style P2 fill:#d3f9d8,stroke:#2f9e44
    style P3 fill:#d3f9d8,stroke:#2f9e44
    style P4 fill:#d3f9d8,stroke:#2f9e44
    style P5 fill:#d3f9d8,stroke:#2f9e44
    style P6 fill:#d3f9d8,stroke:#2f9e44
    style P7 fill:#d3f9d8,stroke:#2f9e44
    style B1 fill:#d0ebff,stroke:#1c7ed6
    style B2 fill:#d0ebff,stroke:#1c7ed6
    style B3 fill:#d0ebff,stroke:#1c7ed6
    style B4 fill:#d0ebff,stroke:#1c7ed6
    style B5 fill:#d0ebff,stroke:#1c7ed6
    style B6 fill:#d0ebff,stroke:#1c7ed6
    style B7 fill:#d0ebff,stroke:#1c7ed6
    style A1 fill:#fff3bf,stroke:#f59f00
    style A2 fill:#fff3bf,stroke:#f59f00
    style A3 fill:#fff3bf,stroke:#f59f00
    style I1 fill:#ffe8cc,stroke:#e8590c
    style I2 fill:#ffe8cc,stroke:#e8590c
    style I3 fill:#ffe8cc,stroke:#e8590c
```

---

## 3. JUSTIFICACIÓN DE DECISIONES TÉCNICAS

### 3.1 Tabla de Decisiones

```mermaid
graph TD
    D1["ADR-001<br/>WebFlux para Product<br/>WebMVC + VThreads para Business"]
    D2["ADR-002<br/>Arquitectura Hexagonal<br/>en ambos servicios"]
    D3["ADR-003<br/>Transactional Outbox<br/>para eventos"]
    D4["ADR-004<br/>Idempotency Key<br/>obligatorio en writes"]
    D5["ADR-005<br/>Strangler Fig Pattern<br/>para migración"]
    D6["ADR-006<br/>Auth service: optimizar<br/>no reescribir"]

    D1 -->|"habilita"| C1["Alta concurrencia<br/>en queries"]
    D1 -->|"simplifica"| C2["Transacciones ACID<br/>en pagos"]
    D2 -->|"facilita"| C3["Testeo y desacoplamiento<br/>de FOH Core Bank"]
    D3 -->|"garantiza"| C4["Consistencia entre<br/>DB y eventos"]
    D4 -->|"previene"| C5["Double-charging<br/>en pagos"]
    D5 -->|"reduce"| C6["Riesgo de migración<br/>incremental"]
    D6 -->|"optimiza"| C7["ROI alto con<br/>esfuerzo bajo"]

    style D1 fill:#d0ebff,stroke:#1c7ed6
    style D2 fill:#d0ebff,stroke:#1c7ed6
    style D3 fill:#d0ebff,stroke:#1c7ed6
    style D4 fill:#d0ebff,stroke:#1c7ed6
    style D5 fill:#d0ebff,stroke:#1c7ed6
    style D6 fill:#d0ebff,stroke:#1c7ed6
```

### ADR-001: WebFlux (Product) vs WebMVC + Virtual Threads (Business)

| Aspecto | Product MS (WebFlux) | Business MS (WebMVC + VThreads) |
|---------|---------------------|---------------------------------|
| **Naturaleza** | Read-heavy (80%+ del tráfico) | Write-heavy (transaccional) |
| **Concurrencia** | Non-blocking I/O, event loop | Virtual Threads (Java 21) |
| **I/O Pattern** | Fan-out a múltiples fuentes FOH | Secuencial: validar → encriptar → ejecutar → auditar |
| **Transacciones** | No requiere ACID | Requiere @Transactional (JPA) |
| **Cache benefit** | Alto (datos repetitivos) | Bajo (cada operación es única) |
| **Latencia target** | <500ms P99 | <1s P99 |

**Justificación:** Product recibe la mayoría del tráfico (consultas de movimientos, campañas, saldos) y se beneficia enormemente del modelo non-blocking para fan-out a múltiples endpoints FOH. Business necesita consistencia transaccional (pago → log → evento) que es más simple y debuggeable con el modelo thread-per-request de WebMVC. Virtual Threads de Java 21 dan la concurrencia equivalente sin la complejidad del modelo reactivo (Mono/Flux).

**Alternativa descartada:** WebFlux para ambos. Razón: @Transactional no funciona de forma nativa con WebFlux/R2DBC para flujos complejos como el Payment Orchestrator que necesita coordinación síncrona entre DB, Redis Lock y llamada a FOH.

---

### ADR-002: Arquitectura Hexagonal (Ports & Adapters)

```mermaid
graph LR
    subgraph "Inbound Adapters"
        REST["REST Controller"]
        GRPC["gRPC (futuro)"]
    end

    subgraph "Domain Core"
        UC["Use Cases<br/>(Input Ports)"]
        SVC["Domain Services"]
        MODEL["Domain Model<br/>Aggregates · VOs · Events"]
    end

    subgraph "Outbound Adapters"
        FOH_A["FOH Adapter<br/>(HTTP + Encryption)"]
        REDIS_A["Redis Adapter<br/>(Cache + Locks)"]
        DB_A["MySQL Adapter<br/>(JPA)"]
        PUB_A["PubSub Adapter<br/>(Events)"]
    end

    REST -->|"implements"| UC
    GRPC -->|"implements"| UC
    UC --> SVC
    SVC --> MODEL
    SVC -->|"Output Ports"| FOH_A & REDIS_A & DB_A & PUB_A

    style MODEL fill:#fff3bf,stroke:#f59f00
    style SVC fill:#d3f9d8,stroke:#2f9e44
```

**Justificación:** Actualmente la lógica de negocio está dispersa entre controladores y servicios que están fuertemente acoplados a `foundation-toh-spring-boot-httpclient`. Con Hexagonal:

1. **Testabilidad:** Se pueden mockear los Output Ports (FOH, Redis, DB) sin depender de infraestructura externa. Hoy los tests requieren Postman mock servers.
2. **Desacoplamiento de FOH:** Si el Core Bank cambia su API, solo se modifica el FohAdapter, no la lógica de negocio.
3. **Evolución:** Permite agregar adaptadores nuevos (ej: gRPC, GraphQL) sin tocar el dominio.
4. **Consistencia:** Los 19 servicios actuales usan 3 patrones distintos (Controller→Service→Repository, Ports/Adapters parcial, y Service→Retrofit directo). Hexagonal unifica esto.

**Alternativa descartada:** Layered architecture tradicional. Razón: Es lo que ya tienen y ha generado el acoplamiento actual entre capas.

---

### ADR-003: Transactional Outbox Pattern

```mermaid
sequenceDiagram
    participant C as Controller
    participant S as PaymentService
    participant DB as MySQL
    participant OP as Outbox Processor
    participant PS as GCP PubSub
    participant N as Notification Service

    C->>S: processPayment(request)
    activate S

    Note over S,DB: Transacción ACID única
    S->>DB: INSERT transaction_log
    S->>DB: INSERT outbox_event (published=false)
    S->>DB: COMMIT

    S-->>C: PaymentResult

    deactivate S

    Note over OP: Scheduled job (cada 1s)
    OP->>DB: SELECT * FROM outbox_events<br/>WHERE published=false
    OP->>PS: publish(event)
    OP->>DB: UPDATE published=true

    PS->>N: Event notification
    N->>N: Process notification

    Note over OP: Si PubSub falla
    OP->>OP: Retry con exponential backoff<br/>Max 5 intentos
    OP->>DB: Si max_retries excedido<br/>→ Dead Letter Queue
```

**Justificación:** El sistema actual (`ext-foh` y `domain-operations-toh`) publica eventos a GCP PubSub directamente en el flujo de la transacción. Esto tiene un problema fundamental:

```
1. BEGIN TRANSACTION
2. INSERT payment_log       ← ✅ Éxito
3. COMMIT                   ← ✅ Éxito
4. pubsub.publish(event)    ← ❌ Si falla, el pago se registró pero no se notificó
```

Con Transactional Outbox, el evento se persiste en la misma transacción que el pago. Un proceso background lo publica a PubSub. Si PubSub falla, se reintenta hasta lograrlo. Garantiza **at-least-once delivery** de forma atómica.

**Alternativa descartada:** Change Data Capture (CDC) con Debezium. Razón: Agrega complejidad operacional significativa (Kafka Connect + Debezium) para un equipo que actualmente no usa Kafka. El Outbox con scheduled job es suficiente para el volumen esperado.

---

### ADR-004: Idempotency Key en Transacciones

```mermaid
sequenceDiagram
    participant App as App Móvil
    participant API as Business MS
    participant Lock as Redis Lock
    participant DB as MySQL
    participant FOH as FOH Core Bank

    Note over App: Red inestable → retry automático
    App->>API: POST /payment/ohpay<br/>X-Idempotency-Key: abc-123

    API->>DB: SELECT * FROM idempotency_keys<br/>WHERE key = 'abc-123'
    alt Key no existe (primer intento)
        API->>Lock: SETNX lock:payment:user123 (TTL:30s)
        Lock-->>API: OK (lock adquirido)
        API->>FOH: Ejecutar pago
        FOH-->>API: Pago exitoso
        API->>DB: INSERT idempotency_key + transaction_log
        API->>Lock: DEL lock:payment:user123
        API-->>App: 200 OK {transactionId: "txn-456"}
    else Key ya existe (retry)
        DB-->>API: Response cacheada encontrada
        API-->>App: 200 OK {transactionId: "txn-456"}<br/>(misma respuesta, sin ejecutar de nuevo)
    end

    Note over App: Segundo intento (retry por timeout)
    App->>API: POST /payment/ohpay<br/>X-Idempotency-Key: abc-123
    API->>DB: Key exists → return cached response
    API-->>App: 200 OK {transactionId: "txn-456"}
```

**Justificación:** El sistema actual **no tiene protección contra double-submit**. Si un usuario hace tap dos veces en "Pagar" o el cliente hace retry por timeout, se pueden ejecutar dos pagos. Esto es especialmente crítico porque:

1. Los timeouts actuales son de 100s → alta probabilidad de timeout del cliente
2. No hay distributed locking → requests concurrentes pasan ambos
3. No hay dedup de transacciones → FOH procesa ambos

El patrón de Idempotency Key es estándar en fintech (Stripe, MercadoPago, Yape) y previene double-charging.

---

### ADR-005: Strangler Fig Pattern para Migración

```mermaid
graph LR
    subgraph "Phase 0<br/>Foundation (2 sem)"
        F0["Infra · CI/CD<br/>Observabilidad<br/>Redis Cluster<br/>Archetype Maven"]
    end

    subgraph "Phase 1-2<br/>Product (8 sem)"
        F1["Build Product MS<br/>22 endpoints"]
        F2["Canary Cutover<br/>5% → 100%"]
        F1X["Eliminar 9 servicios<br/>legacy de lectura"]
    end

    subgraph "Phase 3-4<br/>Business (11 sem)"
        F3["Build Business MS<br/>20+ endpoints<br/>SAGA · Idempotency"]
        F4["Blue/Green Cutover<br/>por tipo de operación"]
        F3X["Eliminar 6 servicios<br/>legacy de escritura"]
    end

    subgraph "Phase 5-6<br/>Modernize (10 sem)"
        F5["Migrar ext-foh<br/>Java 8 → 21"]
        F6["Optimizar Auth<br/>Cleanup · Docs"]
    end

    F0 --> F1 --> F2 --> F1X --> F3 --> F4 --> F3X --> F5 --> F6

    style F0 fill:#e8e8e8,stroke:#868e96
    style F1 fill:#d3f9d8,stroke:#2f9e44
    style F2 fill:#d3f9d8,stroke:#2f9e44
    style F1X fill:#ffc9c9,stroke:#e03131
    style F3 fill:#d0ebff,stroke:#1c7ed6
    style F4 fill:#d0ebff,stroke:#1c7ed6
    style F3X fill:#ffc9c9,stroke:#e03131
    style F5 fill:#ffe8cc,stroke:#e8590c
    style F6 fill:#ffe8cc,stroke:#e8590c
```

**Justificación:** Migración big-bang (apagar legacy y encender nuevo) es inaceptable para un sistema financiero en producción. Strangler Fig permite:

1. **Product primero** (read-only) → riesgo bajo, si falla no pierde dinero del usuario
2. **Business después** (writes) → validado con shadow mode antes de cutover
3. **Canary deployment** → rollback automático si error_rate > 0.5%
4. **Sin downtime** → tráfico se mueve gradualmente

**Alternativa descartada:** Feature branching con deploy simultáneo. Razón: Requiere coordinar deploy de 19 servicios, imposible hacer rollback parcial.

---

### ADR-006: Auth Service — Optimizar, no Reescribir

**Justificación:** `gw-auth-foh` ya funciona correctamente y su lógica es simple (token cache + OTP). Reescribirlo tiene alto costo y bajo beneficio. Solo necesita:

| Optimización | Actual | Target | Esfuerzo |
|-------------|--------|--------|----------|
| Redis | Single instance | Redis Cluster | Bajo |
| Timeout FOH | 100s | 5s | Config change |
| Circuit Breaker | No tiene | Resilience4j | 1 día |
| Token refresh | On-demand | Background pre-warm | 2 días |
| Tracing | MDC manual | OpenTelemetry | 1 día |

---

## 4. PATRONES DE ALTA CONCURRENCIA

### 4.1 Vista General de Patrones

```mermaid
graph TB
    subgraph "Nivel 1: Ingress"
        RL["Rate Limiting<br/>(Apigee + App)"]
    end

    subgraph "Nivel 2: Application"
        VT["Virtual Threads<br/>(Java 21)<br/>10K+ concurrent requests"]
        CB["Circuit Breaker<br/>(Resilience4j)<br/>por downstream service"]
        BH["Bulkhead<br/>(Semaphore)<br/>limita presión sobre FOH"]
        TL["Time Limiter<br/>5-15s vs 100s actual"]
    end

    subgraph "Nivel 3: Data"
        MC["Multi-Level Cache<br/>L1: Caffeine (local)<br/>L2: Redis Cluster"]
        DL["Distributed Lock<br/>(Redis SETNX)<br/>prevent double-submit"]
        IK["Idempotency Key<br/>(MySQL)<br/>dedup transacciones"]
    end

    subgraph "Nivel 4: Async"
        OB["Transactional Outbox<br/>atomic event publishing"]
        AE["Async Events<br/>(GCP PubSub)<br/>notifications decoupled"]
    end

    RL --> VT
    VT --> CB & BH & TL
    CB --> MC & DL & IK
    DL --> OB
    OB --> AE

    style RL fill:#ffc9c9,stroke:#e03131
    style VT fill:#d0ebff,stroke:#1c7ed6
    style CB fill:#d0ebff,stroke:#1c7ed6
    style MC fill:#d3f9d8,stroke:#2f9e44
    style DL fill:#fff3bf,stroke:#f59f00
    style OB fill:#e5dbff,stroke:#7950f2
```

### 4.2 Flujo de Pago con todos los Patrones

```mermaid
sequenceDiagram
    participant App as App Móvil
    participant Apigee as Apigee
    participant BIZ as Business MS
    participant Redis as Redis Cluster
    participant DB as MySQL
    participant Auth as Auth Service
    participant FOH as FOH Core Bank
    participant PubSub as GCP PubSub

    App->>Apigee: POST /business/v1/payment/ohpay<br/>X-Idempotency-Key: idem-123

    Note over Apigee: Rate Limit Check<br/>5 pagos/min por usuario
    Apigee->>BIZ: Forward (if under limit)

    Note over BIZ: Virtual Thread asignado (~1KB)

    BIZ->>DB: Check idempotency key 'idem-123'
    DB-->>BIZ: Not found (first attempt)

    BIZ->>Redis: SETNX lock:pay:user456 (TTL:30s)
    Redis-->>BIZ: OK (lock acquired)

    Note over BIZ: Time restriction check (08:00-23:00)

    BIZ->>Auth: getToken(userId)
    Note over Auth: Redis cache hit → return token
    Auth-->>BIZ: Bearer token (from cache)

    Note over BIZ: Encrypt request (RSA+AES)

    BIZ->>FOH: POST /api/payment<br/>(Circuit Breaker: foh-payment-cb)<br/>(Timeout: 10s)<br/>(Bulkhead: max 50 concurrent)
    FOH-->>BIZ: 200 OK {reference: "FOH-789"}

    Note over BIZ,DB: BEGIN TRANSACTION (ACID)
    BIZ->>DB: INSERT transaction_log
    BIZ->>DB: INSERT idempotency_key (TTL:24h)
    BIZ->>DB: INSERT outbox_event (PaymentCompleted)
    Note over BIZ,DB: COMMIT

    BIZ->>Redis: DEL lock:pay:user456
    BIZ-->>Apigee: 200 OK {transactionId, status}
    Apigee-->>App: 200 OK

    Note over DB,PubSub: Async (Outbox Processor, cada 1s)
    DB->>PubSub: Publish PaymentCompletedEvent
    PubSub->>PubSub: Notify subscribers
```

### 4.3 Circuit Breaker — Estados y Comportamiento

```mermaid
stateDiagram-v2
    [*] --> Closed: Inicio

    Closed --> Open: failure_rate > 50%<br/>o slow_call_rate > 80%
    Closed --> Closed: Requests normales<br/>(sliding window: 20 calls)

    Open --> HalfOpen: Después de wait_duration<br/>(30s para FOH, 10s para Auth)
    Open --> Open: Requests rechazados<br/>→ fallback (cache stale o error)

    HalfOpen --> Closed: 5 calls exitosos
    HalfOpen --> Open: Cualquier fallo

    note right of Closed
        Timeouts reducidos:
        FOH general: 10s
        FOH PDF: 15s
        Auth token: 5s
        (vs 100s actual)
    end note

    note right of Open
        Fallback strategy:
        - Product: return stale cache
        - Business: return error + retry info
        - Auth: return cached token if available
    end note
```

### 4.4 Multi-Level Cache Strategy (Product MS)

```mermaid
flowchart TD
    REQ["Request entrante"] --> L1{"L1 Cache<br/>(Caffeine)"}
    L1 -->|"HIT (~0.1ms)"| RES["Response"]
    L1 -->|"MISS"| L2{"L2 Cache<br/>(Redis Cluster)"}
    L2 -->|"HIT (~2ms)"| POP_L1["Populate L1"] --> RES
    L2 -->|"MISS"| FOH_CALL["Llamada a FOH<br/>(+ encryption)"]
    FOH_CALL --> POP_BOTH["Populate L1 + L2"] --> RES

    subgraph "TTL por recurso"
        direction LR
        T1["Products: L1=10min, L2=60min"]
        T2["Campaigns: L1=5min, L2=30min"]
        T3["Customer: L2=10min (no L1)"]
        T4["Transactions: L1=2min, L2=5min"]
        T5["Banks: L1=24h, L2=24h"]
        T6["Savings Balance: L2=2min (no L1)"]
        T7["Card Details: NO CACHE (sensible)"]
    end

    style L1 fill:#d3f9d8,stroke:#2f9e44
    style L2 fill:#d0ebff,stroke:#1c7ed6
    style FOH_CALL fill:#ffc9c9,stroke:#e03131
    style T7 fill:#ffc9c9,stroke:#e03131
```

---

## 5. MAPPING DE SERVICIOS: ACTUAL → NUEVO

### 5.1 Consolidación de Servicios

```mermaid
graph LR
    subgraph "ACTUAL (19 servicios)"
        A1["ux-qry-toh-apigee"]
        A2["gw-qry-toh-apigee"]
        A3["ux-qry-toh-eecc"]
        A4["gw-qry-toh-eecc"]
        A5["ux-ahorroh"]
        A6["gw-qry-ahorroh"]
        A7["ux-details-toh"]
        A8["domain-details-toh"]
        A9["ux-toh"]
        A10["gw-qproducts"]

        A11["ux-cmd-toh-apigee"]
        A12["gw-cmd-toh-apigee"]
        A13["ux-payment-toh"]
        A14["domain-payment-toh"]
        A15["ux-operations-toh"]
        A16["domain-operations-toh"]

        A17["gw-auth-foh"]
        A18["ext-foh"]
        A19["agora-migration-db"]
    end

    subgraph "NUEVO (4 servicios)"
        N1["PRODUCT MS"]
        N2["BUSINESS MS"]
        N3["AUTH SERVICE"]
        N4["INTEGRATION SERVICE"]
    end

    A1 & A2 & A3 & A4 & A5 & A6 & A7 & A8 & A9 & A10 -->|"consolida en"| N1
    A11 & A12 & A13 & A14 & A15 & A16 -->|"consolida en"| N2
    A17 -->|"optimiza como"| N3
    A18 -->|"migra a"| N4
    A19 -.->|"archiva"| X["Decommission"]

    style N1 fill:#d3f9d8,stroke:#2f9e44
    style N2 fill:#d0ebff,stroke:#1c7ed6
    style N3 fill:#fff3bf,stroke:#f59f00
    style N4 fill:#ffe8cc,stroke:#e8590c
    style X fill:#ffc9c9,stroke:#e03131
```

### 5.2 Reducción de Hops por Request

```mermaid
graph LR
    subgraph "ACTUAL: 4 hops"
        C1["App"] -->|"1"| AP1["Apigee"] -->|"2"| UX1["UX Service"] -->|"3"| GW1["Gateway"] -->|"4"| FOH1["FOH"]
    end

    subgraph "NUEVO: 2 hops"
        C2["App"] -->|"1"| AP2["Apigee"] -->|"2"| MS["Product/Business MS"] -->|"*"| FOH2["FOH"]
    end

    style UX1 fill:#ffc9c9,stroke:#e03131
    style GW1 fill:#ffc9c9,stroke:#e03131
    style MS fill:#d3f9d8,stroke:#2f9e44
```

**Justificación:** Cada hop agrega ~5-20ms de latencia de red + serialización/deserialización. Eliminar 2 hops intermedios reduce latencia base en ~10-40ms por request. En el flujo de pago actual, el request atraviesa: Apigee → ux-cmd-toh → gw-cmd-toh → FOH (4 hops). En el nuevo: Apigee → Business MS → FOH (2 hops). Esto es especialmente importante para alta concurrencia donde la latencia acumulada reduce el throughput.

---

## 6. TIMELINE DE MIGRACIÓN

```mermaid
gantt
    title Plan de Migración Tunki TOH
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Phase 0 - Foundation
    Infraestructura + CI/CD              :f0, 2026-03-16, 14d
    Redis Cluster + Observabilidad       :f0b, after f0, 0d

    section Phase 1 - Product Build
    Catalog + Customer                   :p1, after f0, 14d
    Campaigns + Transactions + Queries   :p2, after p1, 14d
    Statements + Savings + Card Details  :p3, after p2, 14d
    Load Testing                         :p4, after p3, 7d

    section Phase 2 - Product Cutover
    Shadow Mode (parallel run)           :c1, after p4, 7d
    Traffic Shift 5% → 100%             :c2, after c1, 7d
    Decommission 9 legacy services       :milestone, c2x, after c2, 0d

    section Phase 3 - Business Build
    Payments + Idempotency + Lock        :b1, after c2, 14d
    Card Ops + Cash Advance/Credit       :b2, after b1, 14d
    Installments + Defer + Credit Line   :b3, after b2, 14d
    PIN + OTP + Outbox + Load Tests      :b4, after b3, 14d

    section Phase 4 - Business Cutover
    Shadow Mode + Read Ops               :bc1, after b4, 7d
    Write Ops Gradual Cutover            :bc2, after bc1, 7d
    Full Cutover + Stabilization         :bc3, after bc2, 7d
    Decommission 6 legacy services       :milestone, bc3x, after bc3, 0d

    section Phase 5 - Modernize
    ext-foh Java 8 → 21                 :m1, after bc3, 28d
    Auth optimization                    :m2, after m1, 14d

    section Phase 6 - Cleanup
    Cleanup V0 endpoints + libs          :cl1, after m2, 14d
    Documentation + Runbooks             :cl2, after cl1, 14d
```

---

## 7. COMPARATIVA FINAL

```mermaid
graph TB
    subgraph "AS-IS"
        direction TB
        AS_S["19 Microservicios"]
        AS_J["Java 8 + 21 (mixto)"]
        AS_T["Timeouts: 100s"]
        AS_CB["Circuit Breaker: 1/19"]
        AS_R["Redis: Single Instance"]
        AS_M["MySQL Pool: 10"]
        AS_I["Sin Idempotency"]
        AS_H["4 hops por request"]
        AS_TPS["~100-200 TPS"]
    end

    subgraph "TO-BE"
        direction TB
        TO_S["4 Microservicios"]
        TO_J["Java 21 (unificado)"]
        TO_T["Timeouts: 5-15s"]
        TO_CB["Circuit Breaker: 4/4"]
        TO_R["Redis Cluster: 6 nodos"]
        TO_M["MySQL Pool: 50"]
        TO_I["Idempotency Key + Dist. Lock"]
        TO_H["2 hops por request"]
        TO_TPS[">1000 TPS target"]
    end

    AS_S -->|"consolida"| TO_S
    AS_J -->|"unifica"| TO_J
    AS_T -->|"reduce 90%"| TO_T
    AS_CB -->|"generaliza"| TO_CB
    AS_R -->|"escala"| TO_R
    AS_M -->|"5x"| TO_M
    AS_I -->|"implementa"| TO_I
    AS_H -->|"elimina 2"| TO_H
    AS_TPS -->|"5-10x"| TO_TPS

    style AS_S fill:#ffc9c9,stroke:#e03131
    style AS_T fill:#ffc9c9,stroke:#e03131
    style AS_CB fill:#ffc9c9,stroke:#e03131
    style AS_I fill:#ffc9c9,stroke:#e03131
    style TO_S fill:#d3f9d8,stroke:#2f9e44
    style TO_T fill:#d3f9d8,stroke:#2f9e44
    style TO_CB fill:#d3f9d8,stroke:#2f9e44
    style TO_I fill:#d3f9d8,stroke:#2f9e44
    style TO_TPS fill:#d3f9d8,stroke:#2f9e44
```

---

## 8. RESUMEN DE RIESGOS Y MITIGACIÓN

```mermaid
quadrantChart
    title Matriz de Riesgos
    x-axis "Baja Probabilidad" --> "Alta Probabilidad"
    y-axis "Bajo Impacto" --> "Alto Impacto"
    quadrant-1 "Monitorear"
    quadrant-2 "Mitigar Activamente"
    quadrant-3 "Aceptar"
    quadrant-4 "Plan de Contingencia"
    "FOH no soporta concurrencia": [0.45, 0.85]
    "Encryption breaks en migración": [0.5, 0.8]
    "ext-foh migration rompe contratos": [0.75, 0.7]
    "Team learning curve": [0.8, 0.4]
    "Redis Cluster failover": [0.2, 0.75]
    "Data inconsistency en cutover": [0.25, 0.85]
    "Apigee routing errors": [0.4, 0.5]
    "Performance regression": [0.3, 0.55]
```

| Riesgo | Mitigación |
|--------|------------|
| **FOH no soporta mayor concurrencia** | Bulkhead pattern limita calls concurrentes. Negociar rate limits con FOH. |
| **Encryption breaks** | Tests con payloads reales de FOH. WireMock con responses encriptadas. |
| **ext-foh migration** | Consumer-driven contract tests. Migración incremental Spring Boot 2.3→2.7→3.x. |
| **Team learning curve** | Workshops de WebFlux y Hexagonal previos. Product MS primero (menor riesgo). |
| **Redis Cluster failover** | Fallback a FOH directo. Lock con TTL auto-release. |
| **Data inconsistency** | Shadow mode + response comparison antes de cutover real. |
| **Apigee routing errors** | Feature flags adicionales. Kill switch por servicio. |
| **Performance regression** | Load tests automatizados en CI. Benchmark pre/post cutover. |

---

---

## 9. MODELO C4 — VISTAS ARQUITECTÓNICAS

### 9.1 Nivel 1: System Context Diagram

Muestra el sistema Tunki TOH y sus relaciones con actores externos y sistemas.

```mermaid
graph TB
    subgraph "Actores"
        USER["👤 Usuario Final<br/>(App Móvil / Web)"]
        OPS["👤 Equipo de Operaciones<br/>(Monitoreo / Soporte)"]
    end

    subgraph "Sistema Tunki TOH"
        TUNKI["🏛️ Tunki TOH Platform<br/><br/>Sistema de gestión de Tarjeta OH<br/>Pagos · Consultas · Operaciones<br/>Estados de Cuenta · AhorroH"]
    end

    subgraph "Sistemas Externos"
        FOH["🏦 FOH Core Banking<br/>(Financiera OH)<br/><br/>Core bancario externo<br/>Procesamiento de transacciones<br/>Datos de cuenta y tarjeta"]

        PUBSUB["☁️ GCP PubSub<br/><br/>Message broker<br/>Event streaming"]

        APIGEE_EXT["🔒 Apigee<br/>(Google Cloud)<br/><br/>API Management<br/>Rate limiting · Auth"]

        OTEL_EXT["📊 OpenTelemetry<br/>Collector<br/><br/>Observabilidad centralizada<br/>Traces · Metrics · Logs"]
    end

    USER -->|"HTTPS/REST<br/>Consultas, pagos,<br/>operaciones de tarjeta"| TUNKI
    OPS -->|"HTTPS<br/>Dashboards,<br/>alertas, logs"| OTEL_EXT
    TUNKI -->|"HTTPS/REST<br/>Encrypted (RSA+AES)<br/>Transacciones financieras"| FOH
    TUNKI -->|"gRPC<br/>Domain Events<br/>(pagos, notificaciones)"| PUBSUB
    TUNKI -->|"HTTPS<br/>Routing, throttling,<br/>API keys"| APIGEE_EXT
    TUNKI -->|"OTLP<br/>Traces, metrics,<br/>structured logs"| OTEL_EXT

    style TUNKI fill:#438dd5,stroke:#2e6295,color:#fff
    style FOH fill:#999999,stroke:#6b6b6b,color:#fff
    style PUBSUB fill:#999999,stroke:#6b6b6b,color:#fff
    style APIGEE_EXT fill:#999999,stroke:#6b6b6b,color:#fff
    style OTEL_EXT fill:#999999,stroke:#6b6b6b,color:#fff
```

### 9.2 Nivel 2: Container Diagram

Muestra los containers (aplicaciones desplegables) dentro del sistema y sus interacciones.

```mermaid
graph TB
    USER["👤 Usuario Final"]

    subgraph "Tunki TOH Platform"
        APIGEE["🔒 API Gateway<br/>(Apigee)<br/><br/>Rate limiting<br/>Routing · Canary<br/>API key validation"]

        subgraph "Containers Desplegables"
            PRODUCT["🟢 Product MS<br/>(Spring Boot 3.5 / WebFlux)<br/><br/>Java 21 · Netty<br/>Consultas de producto,<br/>movimientos, EECC,<br/>campañas, AhorroH,<br/>datos de tarjeta"]

            BUSINESS["🔵 Business MS<br/>(Spring Boot 3.5 / WebMVC)<br/><br/>Java 21 · Virtual Threads<br/>Pagos, operaciones de<br/>tarjeta, avance efectivo,<br/>cambio de PIN, pase<br/>a cuotas, línea de crédito"]

            AUTH["🟡 Auth Service<br/>(Spring Boot 3.5)<br/><br/>Java 21<br/>Tokens FOH OAuth<br/>OTP management<br/>Session cache"]

            INTEGRATION["🟠 Integration Service<br/>(Spring Boot 3.5)<br/><br/>Java 21 (migrado de Java 8)<br/>Adaptador FOH externo<br/>Notificaciones<br/>CashOut processing"]
        end

        subgraph "Data Stores"
            REDIS["🔴 Redis Cluster<br/>(6 nodos: 3M + 3R)<br/><br/>L2 Cache · Distributed Locks<br/>Token Cache · Sessions"]

            MYSQL["🐬 MySQL<br/><br/>Idempotency keys<br/>Transaction audit log<br/>Outbox events<br/>PIN attempt counter"]
        end
    end

    subgraph "Sistemas Externos"
        FOH["🏦 FOH Core Banking"]
        PUBSUB["☁️ GCP PubSub"]
    end

    USER -->|"HTTPS"| APIGEE
    APIGEE -->|"Queries"| PRODUCT
    APIGEE -->|"Commands"| BUSINESS
    APIGEE -->|"Auth"| AUTH

    PRODUCT -->|"Reactive WebClient<br/>encrypted + CB + retry"| FOH
    PRODUCT -->|"R2DBC Reactive"| REDIS
    PRODUCT -->|"Token request"| AUTH

    BUSINESS -->|"HTTP Client<br/>encrypted + CB + idempotency"| FOH
    BUSINESS -->|"JPA/Hibernate"| MYSQL
    BUSINESS -->|"Lettuce<br/>locks + cache"| REDIS
    BUSINESS -->|"Token request"| AUTH
    BUSINESS -->|"Outbox → publish"| PUBSUB

    AUTH -->|"OAuth2 token"| FOH
    AUTH -->|"Jedis<br/>token cache"| REDIS

    PUBSUB -->|"Event subscription"| INTEGRATION
    INTEGRATION -->|"HTTP"| FOH

    style PRODUCT fill:#51cf66,stroke:#2f9e44,color:#fff
    style BUSINESS fill:#339af0,stroke:#1c7ed6,color:#fff
    style AUTH fill:#fcc419,stroke:#f59f00
    style INTEGRATION fill:#ff922b,stroke:#e8590c,color:#fff
    style REDIS fill:#ff6b6b,stroke:#e03131,color:#fff
    style MYSQL fill:#20c997,stroke:#0ca678,color:#fff
    style FOH fill:#999999,stroke:#6b6b6b,color:#fff
```

### 9.3 Nivel 3: Component Diagram — Product Microservice

```mermaid
graph TB
    subgraph "Product Microservice"
        subgraph "API Layer (Inbound Adapters)"
            PC["ProductController"]
            CSC["CardStatementController"]
            CC["CampaignController"]
            CDC["CardDetailController"]
            SC["SavingsController"]
            CUC["CustomerController"]
            TC["TransactionController"]
        end

        subgraph "Domain Layer (Use Cases + Services)"
            PCUC["GetProductCatalogUseCase"]
            CSUC["GetCardStatementsUseCase"]
            CCUC["GetCampaignsUseCase"]
            CDUC["GetCardDetailUseCase"]
            SSUC["GetSavingsAccountUseCase"]
            CUUC["GetCustomerUseCase"]
            THUC["GetTransactionHistoryUseCase"]
        end

        subgraph "Infrastructure Layer (Outbound Adapters)"
            subgraph "FOH Adapters"
                FPA["FohProductAdapter"]
                FSA["FohStatementAdapter"]
                FCA["FohCampaignAdapter"]
                FCDA["FohCardDetailAdapter"]
                FSSA["FohSavingsAdapter"]
                FCUA["FohCustomerAdapter"]
                FTA["FohTransactionAdapter"]
            end
            subgraph "Cross-Cutting"
                CACHE["MultiLevelCacheAdapter<br/>L1: Caffeine · L2: Redis"]
                AUTH_A["AuthTokenAdapter"]
                ENCRYPT["FohEncryptionModule<br/>RSA + AES"]
            end
        end
    end

    PC --> PCUC
    CSC --> CSUC
    CC --> CCUC
    CDC --> CDUC
    SC --> SSUC
    CUC --> CUUC
    TC --> THUC

    PCUC --> FPA & CACHE & AUTH_A
    CSUC --> FSA & CACHE
    CCUC --> FCA & CACHE
    CDUC --> FCDA & ENCRYPT
    SSUC --> FSSA & ENCRYPT
    CUUC --> FCUA & CACHE
    THUC --> FTA & CACHE

    FPA & FSA & FCA & FCDA & FSSA & FCUA & FTA --> ENCRYPT

    style PC fill:#d3f9d8,stroke:#2f9e44
    style CSC fill:#d3f9d8,stroke:#2f9e44
    style CC fill:#d3f9d8,stroke:#2f9e44
    style CDC fill:#d3f9d8,stroke:#2f9e44
    style SC fill:#d3f9d8,stroke:#2f9e44
    style CUC fill:#d3f9d8,stroke:#2f9e44
    style TC fill:#d3f9d8,stroke:#2f9e44
    style CACHE fill:#fff3bf,stroke:#f59f00
    style ENCRYPT fill:#ffc9c9,stroke:#e03131
```

### 9.4 Nivel 3: Component Diagram — Business Microservice

```mermaid
graph TB
    subgraph "Business Microservice"
        subgraph "API Layer (Inbound Adapters)"
            PAY_C["PaymentController"]
            CARD_C["CardOperationController"]
            CASH_C["CashAdvanceController"]
            CREDIT_C["CashCreditController"]
            INST_C["InstallmentPlanController"]
            PIN_C["PinController"]
            OTP_C["OtpController"]
            DEFER_C["DeferController"]
            LINE_C["CreditLineController"]
        end

        subgraph "Domain Layer (Use Cases + Services)"
            PAY_O["PaymentOrchestrator<br/>(SAGA Pattern)"]
            CARD_S["CardOperationService"]
            CASH_S["CashAdvanceService"]
            CREDIT_S["CashCreditService"]
            INST_S["InstallmentPlanService"]
            PIN_S["PinManagementService"]
            OTP_S["OtpOrchestrationService"]
            DEFER_S["DeferPaymentService"]
            LINE_S["CreditLineService"]
        end

        subgraph "Infrastructure Layer (Outbound Adapters)"
            subgraph "FOH Adapters"
                FPAY["FohPaymentAdapter"]
                FCARD["FohCardOpAdapter"]
                FCASH["FohCashAdapter"]
                FPIN["FohPinAdapter"]
                FINST["FohInstallmentAdapter"]
            end
            subgraph "Persistence"
                TX_LOG["TransactionLogAdapter<br/>(MySQL JPA)"]
                IDEM["IdempotencyAdapter<br/>(MySQL)"]
                OUTBOX["OutboxEventAdapter<br/>(MySQL)"]
            end
            subgraph "Cross-Cutting"
                LOCK["DistributedLockAdapter<br/>(Redis SETNX)"]
                AUTH_B["AuthTokenAdapter"]
                OTP_A["OtpComponentAdapter"]
                ENCRYPT_B["FohEncryptionModule"]
                EVENTS["EventPublisher<br/>(PubSub via Outbox)"]
            end
        end
    end

    PAY_C --> PAY_O
    CARD_C --> CARD_S
    CASH_C --> CASH_S
    CREDIT_C --> CREDIT_S
    INST_C --> INST_S
    PIN_C --> PIN_S
    OTP_C --> OTP_S
    DEFER_C --> DEFER_S
    LINE_C --> LINE_S

    PAY_O --> FPAY & IDEM & LOCK & TX_LOG & OUTBOX & AUTH_B
    CARD_S --> FCARD & TX_LOG
    CASH_S --> FCASH & IDEM & LOCK & TX_LOG
    CREDIT_S --> FCASH & IDEM & LOCK
    INST_S --> FINST & IDEM & LOCK
    PIN_S --> FPIN & ENCRYPT_B & OTP_A
    OTP_S --> OTP_A
    DEFER_S --> FINST & IDEM
    LINE_S --> FCASH & IDEM

    OUTBOX -.->|"Scheduled poll"| EVENTS

    style PAY_C fill:#d0ebff,stroke:#1c7ed6
    style PAY_O fill:#e5dbff,stroke:#7950f2
    style LOCK fill:#fff3bf,stroke:#f59f00
    style IDEM fill:#fff3bf,stroke:#f59f00
    style OUTBOX fill:#fff3bf,stroke:#f59f00
    style ENCRYPT_B fill:#ffc9c9,stroke:#e03131
```

### 9.5 Nivel 4: Code Diagram — Payment Orchestrator (detalle)

```mermaid
classDiagram
    class PaymentController {
        +processOhPay(request, idempotencyKey) PaymentResult
        +processAhorramas(request, idempotencyKey) PaymentResult
        +getPaymentDetails(userId, paymentType) PaymentDetailResponse
        +getAccounts(userId) PaymentMethodResponse
        +generateDebitBilling(request) DebitBillingResponse
        +getDebitConfirmation(orderNumber) DebitConfirmation
    }

    class ProcessPaymentUseCase {
        <<interface>>
        +execute(command) PaymentResult
    }

    class PaymentOrchestrator {
        -idempotencyPort IdempotencyPort
        -distributedLockPort DistributedLockPort
        -authTokenPort AuthTokenPort
        -fohPaymentPort FohPaymentPort
        -transactionLogPort TransactionLogPort
        -eventPublisherPort EventPublisherPort
        -timeValidator TimeRestrictionValidator
        -encryptor FohRequestEncryptor
        +execute(command) PaymentResult
    }

    class Payment {
        <<Aggregate Root>>
        -paymentId String
        -userId String
        -method PaymentMethod
        -amount BigDecimal
        -currency String
        -status PaymentStatus
        -fohReferenceId String
        -createdAt Instant
        +validate() void
        +complete(fohRef) void
        +fail(errorCode, message) void
    }

    class PaymentMethod {
        <<enumeration>>
        OHPAY
        AHORRAMAS
        DEBIT
    }

    class PaymentStatus {
        <<enumeration>>
        INITIATED
        PROCESSING
        COMPLETED
        FAILED
        COMPENSATED
    }

    class PaymentCompletedEvent {
        <<Domain Event>>
        -transactionId String
        -userId String
        -amount BigDecimal
        -method PaymentMethod
        -fohReferenceId String
        -timestamp Instant
    }

    class FohPaymentPort {
        <<interface>>
        +executePayment(token, request) FohPaymentResponse
    }

    class IdempotencyPort {
        <<interface>>
        +findByKey(key) Optional~PaymentResult~
        +save(key, result, ttl) void
    }

    class DistributedLockPort {
        <<interface>>
        +tryAcquire(key, ttl) boolean
        +release(key) void
    }

    PaymentController --> ProcessPaymentUseCase
    ProcessPaymentUseCase <|.. PaymentOrchestrator
    PaymentOrchestrator --> Payment
    PaymentOrchestrator --> FohPaymentPort
    PaymentOrchestrator --> IdempotencyPort
    PaymentOrchestrator --> DistributedLockPort
    PaymentOrchestrator ..> PaymentCompletedEvent : "publica"
    Payment --> PaymentMethod
    Payment --> PaymentStatus
```

---

## 10. GUÍA BREVE DE IMPLEMENTACIÓN

### 10.1 Prerrequisitos

| Item | Detalle |
|------|---------|
| **JDK** | OpenJDK 21+ (con virtual threads habilitados) |
| **Build** | Maven 3.9+ |
| **IDE** | IntelliJ IDEA 2024.x+ (soporte nativo Spring Boot 3.5) |
| **Infra local** | Docker + Docker Compose (Redis, MySQL, PubSub emulator) |
| **CI/CD** | Azure DevOps Pipelines (existente) |
| **Observabilidad** | OpenTelemetry Collector + Prometheus + Grafana |

### 10.2 Cómo empezar — Product Microservice

**Paso 1: Crear proyecto base**
```
Usar Spring Initializr (start.spring.io):
  - Spring Boot 3.5.x
  - Java 21
  - Dependencies: WebFlux, Actuator, Validation,
    Data Redis Reactive, Cache
  - Package: pe.indigital.tunki.product
```

**Paso 2: Estructura hexagonal**
```
Crear la estructura de packages:
  api/rest/         → Controllers (inbound adapters)
  api/dto/          → Request/Response DTOs
  domain/model/     → Aggregates, Value Objects
  domain/port/input/ → Use Case interfaces
  domain/port/output/ → Driven Port interfaces
  domain/service/   → Use Case implementations
  infrastructure/   → Adapters (FOH, Redis, Auth)
```

**Paso 3: Migrar primer endpoint (Catalog)**
```
1. Copiar lógica de negocio de gw-qproducts-toh
   (ProductFohServiceImpl → ProductCatalogService)
2. Adaptar Retrofit client → WebClient reactive
3. Reutilizar tunki-encrypt-util para encryption
4. Implementar cache multi-nivel (Caffeine + Redis)
5. Agregar circuit breaker (Resilience4j)
6. Escribir tests (WireMock para FOH mock)
```

**Paso 4: Repetir por cada aggregate**
```
Por cada dominio (Campaigns, Statements, etc.):
1. Crear Controller + DTOs
2. Definir Use Case interface (Input Port)
3. Implementar Service
4. Crear FOH Adapter (Output Port implementation)
5. Configurar cache TTLs específicos
6. Escribir unit + integration tests
```

### 10.3 Cómo empezar — Business Microservice

**Paso 1: Crear proyecto base**
```
Spring Initializr:
  - Spring Boot 3.5.x, Java 21
  - Dependencies: Web, JPA, MySQL Driver, Flyway,
    Data Redis, Actuator, Validation, AOP
  - Package: pe.indigital.tunki.business

Habilitar virtual threads:
  spring.threads.virtual.enabled=true
```

**Paso 2: Setup de base de datos**
```
1. Crear Flyway migration V1__create_business_tables.sql
   (idempotency_keys, transaction_log, outbox_events, pin_attempts)
2. Configurar HikariCP (pool: 50, idle: 10)
3. Configurar Redis connection (distributed locks)
```

**Paso 3: Implementar Payment Orchestrator**
```
1. Crear IdempotencyInterceptor (check X-Idempotency-Key header)
2. Implementar RedisDistributedLock (SETNX + TTL)
3. Migrar lógica de pago de ux-cmd-toh + domain-payment-toh
4. Agregar TransactionLog (audit trail)
5. Implementar OutboxEventPublisher
6. Crear OutboxProcessor (scheduled job cada 1s)
7. Escribir tests (Testcontainers para MySQL + Redis)
```

**Paso 4: Repetir por cada operación**
```
Para cada operación (Card Config, Cash Advance, PIN, etc.):
1. Migrar lógica del servicio legacy correspondiente
2. Agregar idempotency donde aplique (writes financieros)
3. Agregar distributed lock donde aplique
4. Configurar circuit breaker para el downstream
5. Emitir domain events via outbox
6. Tests unitarios + integración
```

### 10.4 Cutover — Checklist de Go-Live

```
Pre-deploy:
  □ Todos los endpoints implementados y testeados
  □ Load tests pasados (>1000 TPS, P99 <1s)
  □ Circuit breakers validados bajo fallo
  □ Dashboards de Grafana configurados
  □ Alertas configuradas (error_rate, latency, TPS)
  □ Runbook de rollback documentado

Deploy (shadow mode):
  □ Deploy nuevo servicio en producción
  □ Apigee configurado para mirror traffic
  □ Comparar responses legacy vs nuevo (1 semana)
  □ Corregir discrepancias

Cutover:
  □ Día 1: 5% tráfico (canary)
  □ Día 2: 25% si métricas OK
  □ Día 3: 50%
  □ Día 4: 75%
  □ Día 5: 100%
  □ Rollback automático si error_rate > 0.5%

Post-cutover:
  □ Monitorear 2 semanas en 100%
  □ Descomisionar servicios legacy
  □ Archivar repos en Azure DevOps
```

### 10.5 Docker Compose para desarrollo local

```yaml
# docker-compose.yml (entorno de desarrollo local)
version: '3.8'
services:
  mysql:
    image: mysql:8.0.33
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: us_business_toh
    ports: ["3306:3306"]

  redis-node-1:
    image: redis:7-alpine
    command: redis-server --cluster-enabled yes --port 6379
    ports: ["6379:6379"]

  redis-node-2:
    image: redis:7-alpine
    command: redis-server --cluster-enabled yes --port 6380
    ports: ["6380:6380"]

  redis-node-3:
    image: redis:7-alpine
    command: redis-server --cluster-enabled yes --port 6381
    ports: ["6381:6381"]

  pubsub-emulator:
    image: gcr.io/google.com/cloudsdktool/google-cloud-cli
    command: gcloud beta emulators pubsub start --host-port=0.0.0.0:8085
    ports: ["8085:8085"]

  prometheus:
    image: prom/prometheus
    volumes: ["./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml"]
    ports: ["9090:9090"]

  grafana:
    image: grafana/grafana
    ports: ["3000:3000"]
    depends_on: [prometheus]
```

---

## DOCUMENTOS RELACIONADOS

| Documento | Descripcion | Ruta |
|-----------|-------------|------|
| Propuesta v3.4 (vigente) | 15 MS, endpoints, timeline, stack | [`migration-proposal-v3.md`](migration-proposal-v3.md) |
| Propuesta v1 (historico) | Propuesta original 19→4 MS | [`migration-proposal-toh.md`](migration-proposal-toh.md) |
| Indice completo | Hub de navegacion de toda la suite | [`as-is-repos/README.md`](as-is-repos/README.md) |

> **Suite de Arquitectura Tunki TOH v3.4** — Ver [`as-is-repos/README.md`](as-is-repos/README.md) para el indice completo de documentacion.
