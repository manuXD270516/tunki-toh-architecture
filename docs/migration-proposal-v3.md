# Propuesta de Migracion Arquitectonica — Tunki TOH v3
## 15 Microservicios por Scope: Journey · Producto · Negocio

**Fecha:** 2026-03-11 | **Version:** 3.4
**Referencia:** Clasificacion de scopes por Diego Humpire Silva, Features SIP, Flujos Figma
**Base tecnica:** MongoDB 7.x, Spring Boot 4.0, Java 25 LTS, Per-Endpoint Timeouts, Outbox Change Streams (ver v2)
**Convencion de nombres:** `{tipo}-sip-toh-{micro}` (jn/pd/bs)

---

## Indice

1. [Principios de Diseno](#1-principios-de-diseno)
2. [Los 15 Microservicios](#2-los-15-microservicios)
3. [Convencion de Endpoints](#3-convencion-de-endpoints)
4. [Capa Journey — 1 Microservicio](#4-capa-journey--1-microservicio)
5. [Capa de Producto — 8 Microservicios](#5-capa-de-producto--8-microservicios)
6. [Capa de Negocio — 6 Microservicios](#6-capa-de-negocio--6-microservicios)
7. [Integracion con Core Services — Mapa por MS](#7-integracion-con-core-services--mapa-por-ms)
8. [Stack Tecnologico](#8-stack-tecnologico)
9. [Timeouts Per-Endpoint](#9-timeouts-per-endpoint)
10. [Timeline](#10-timeline)
11. [Estrategia Multi-Canal](#11-estrategia-multi-canal)
12. [Resumen Ejecutivo](#12-resumen-ejecutivo)

---

## 1. PRINCIPIOS DE DISENO

### 1.1 Modelo de 3 Capas

| Scope | Prefijo | Definicion | Naturaleza | MS |
|-------|---------|-----------|------------|-----|
| **Journey** | `jn` | Orquestacion de flujos de usuario, routing | Webflux, non-blocking | 1 |
| **Producto** | `pd` | Expone informacion del producto + sub-productos financieros derivados de campanas | Read-heavy (producto), Campaign-driven (sub-producto) | 8 |
| **Negocio** | `bs` | Flujo transaccional que involucra logica de negocio, validacion OTP, operaciones sobre tarjeta | Write-heavy, transaccional | 6 |

> **Nota:** Los sub-productos (cash-credit, cash-advance, defer, credit-line) comparten el prefijo `pd` con los productos. Internamente se distinguen como "sub-productos" porque son activados por campanas y sus operaciones de ejecucion pasan por `bs-sip-toh-product-requests` para validacion OTP.

### 1.2 Convencion de Nombres

Todos los microservicios siguen la convencion:

```
{tipo}-sip-toh-{micro}
```

| Segmento | Descripcion | Valores |
|----------|-------------|---------|
| `{tipo}` | Clasificacion por scope | `jn`, `pd`, `bs` |
| `sip-toh` | Identificador del producto (Tarjeta SIP / Tarjeta OH) | Fijo |
| `{micro}` | Nombre del microservicio | `home`, `payments`, `cash-credit`, etc. |

### 1.3 Principio de Integracion con Core Services

Cada microservicio **integra directamente** con los endpoints del Core Bank que necesita segun su dominio. No existe un servicio intermediario ni orquestador central para core services. A medida que un MS requiere datos o ejecutar operaciones en el Core Bank, realiza la invocacion directamente al core service correspondiente.

```mermaid
graph LR
    subgraph "Microservicios Tunki TOH (15 MS)"
        MS1["MS de Dominio A"]
        MS2["MS de Dominio B"]
        MS3["MS de Dominio N"]
    end

    subgraph "Core Services (existentes)"
        CS1["us-core-customer"]
        CS2["us-core-account"]
        CS3["us-core-operation"]
        CS4["us-core-user"]
        CS5["us-core-worker"]
        CS6["us-core-commerce"]
        CS7["us-component-notification"]
        CS8["us-component-cache"]
    end

    MS1 -->|"HTTP directo<br/>segun necesidad"| CS1
    MS1 -->|"HTTP directo"| CS2
    MS2 -->|"HTTP directo"| CS3
    MS2 -->|"HTTP directo"| CS4
    MS3 -->|"HTTP directo"| CS7

    style MS1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style MS2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style MS3 fill:#339af0,stroke:#1c7ed6,color:#fff
```

**Regla:** Cada MS solo invoca los core services que pertenecen a su dominio. Si en el futuro necesita un core service adicional, se agrega la integracion en ese MS — no se crea un intermediario.

---

## 2. LOS 15 MICROSERVICIOS

### 2.1 Vista General

#### Request Flow — Routing del Dispatcher a los 15 MS

```mermaid
graph TB
    APP["📱 App Movil / Web / Desktop"] --> APIGEE["🌐 Apigee<br/>Rate Limit · Auth · Routing"]
    APIGEE --> DISP

    subgraph journey ["🟡 CAPA JOURNEY (1 MS)"]
        DISP["jn-sip-toh-dispatcher<br/><i>WebFlux · Channel-Aware</i>"]
    end

    subgraph product ["🟠 CAPA DE PRODUCTO (8 MS)"]
        direction LR
        subgraph prod_core ["Producto"]
            P1["home<br/><i>6 ep</i>"]
            P2["eecc<br/><i>8 ep</i>"]
            P3["campaigns<br/><i>5 ep</i>"]
            P4["installments<br/><i>8 ep</i>"]
        end
        subgraph prod_sub ["Sub-Producto"]
            P5["cash-credit<br/><i>6 ep</i>"]
            P6["cash-advance<br/><i>3 ep</i>"]
            P7["defer<br/><i>5 ep</i>"]
            P8["credit-line<br/><i>3 ep</i>"]
        end
    end

    subgraph business ["🔵 CAPA DE NEGOCIO (6 MS)"]
        direction LR
        B1["payments<br/><i>6 ep</i>"]
        B2["product-requests<br/><i>5 ep · OTP</i>"]
        B3["activation<br/><i>4 ep</i>"]
        B4["card-change-pin<br/><i>2 ep</i>"]
        B5["card-config<br/><i>3 ep</i>"]
        B6["card-cvv-data<br/><i>4 ep</i>"]
    end

    DISP --> P1 & P2 & P3 & P4
    DISP -->|"Simulations<br/>(directo, sin OTP)"| P5 & P6 & P7 & P8
    DISP --> B1 & B2 & B3 & B4 & B5 & B6

    P3 -.->|"Navegacion<br/>(gateway READ)"| P5 & P6 & P7 & P8
    B2 ==>|"Ejecutar post-OTP<br/>(interno WRITE)"| P5 & P6 & P7 & P8

    style DISP fill:#fcc419,stroke:#f59f00,color:#000
    style P1 fill:#ff922b,stroke:#e8590c,color:#fff
    style P2 fill:#ff922b,stroke:#e8590c,color:#fff
    style P3 fill:#ff922b,stroke:#e8590c,color:#fff
    style P4 fill:#ff922b,stroke:#e8590c,color:#fff
    style P5 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P6 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P7 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P8 fill:#e8590c,stroke:#c92a2a,color:#fff
    style B1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B3 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B4 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B5 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B6 fill:#339af0,stroke:#1c7ed6,color:#fff
```

> **Leyenda:** 🟠 naranja claro = Producto, 🟠 naranja oscuro = Sub-Producto (mismo prefijo `pd`), 🔵 azul = Negocio
> **Nota:** Todos los labels usan nombre corto. Nombre completo: `pd-sip-toh-{nombre}` (Producto) / `bs-sip-toh-{nombre}` (Negocio).
> **Linea punteada (-.->):** Navegacion — `campaigns` actua como gateway READ a sub-productos (elegibilidad, info de campana).
> **Linea gruesa (==>):** Ejecucion OTP — `product-requests` delega ejecucion post-OTP a sub-productos (WRITE).

#### Data Dependencies — Infraestructura compartida

```mermaid
graph LR
    subgraph capas ["15 Microservicios"]
        PD["🟠 8 Producto"]
        BS["🔵 6 Negocio"]
    end

    MONGO[("🍃 MongoDB 7.x<br/>14 databases")]
    REDIS[("🔴 Redis Cluster<br/>Cache L2 + Locks")]
    PUBSUB["☁️ GCP Pub/Sub<br/>Domain Events"]
    CS["🏛️ Core Services<br/>8 servicios (customer, account,<br/>operation, user, worker,<br/>commerce, notification, cache)"]

    PD -->|"DB propia por MS"| MONGO
    BS -->|"DB propia por MS"| MONGO

    PD -->|"Cache L1+L2"| REDIS
    BS -->|"Locks + Cache"| REDIS

    BS -->|"Outbox (payments)"| PUBSUB
    PD -->|"Outbox (cash-credit,<br/>cash-advance)"| PUBSUB

    PD --> CS
    BS --> CS

    style MONGO fill:#00684a,stroke:#004d40,color:#fff
    style REDIS fill:#ff6b6b,stroke:#e03131,color:#fff
    style PD fill:#ff922b,stroke:#e8590c,color:#fff
    style BS fill:#339af0,stroke:#1c7ed6,color:#fff
```

> **Nota:** `jn-sip-toh-dispatcher` no tiene DB ni conecta a Core Services — solo enruta.

### 2.2 Mapping Features SIP → Microservicios

| # | Feature SIP | Scope | MS | Justificacion de scope |
|---|-------------|-------|-----|----------------------|
| 01 | Vista producto & movimientos | 🟠 Producto | `pd-sip-toh-home` | Expone datos del producto, no orquesta procesos |
| 02 | Activacion | 🔵 Negocio | `bs-sip-toh-activation` | Logica: validar elegibilidad + cambiar estado en core |
| 03 | Config permisos/botones | 🔵 Negocio | `bs-sip-toh-card-config` | Modifica estado de configuracion en core |
| 04 | Cambio de PIN | 🔵 Negocio | `bs-sip-toh-card-change-pin` | Info tarjeta + logica sensible + OTP + encryption |
| 05 | Datos tarjeta titular | 🔵 Negocio | `bs-sip-toh-card-cvv-data` | Datos PCI-DSS sensibles, OTP obligatorio, encryption |
| 06 | Datos tarjeta adicionales | 🔵 Negocio | `bs-sip-toh-card-cvv-data` | Mismo bounded context que #05 |
| 07 | Estado de cuenta | 🟠 Producto | `pd-sip-toh-eecc` | Expone informacion financiera del producto |
| — | Campanas & sub-productos | 🟠 Producto | `pd-sip-toh-campaigns` | Listar campanas, elegibilidad general (READ) |
| — | Validacion OTP sub-productos | 🔵 Negocio | `bs-sip-toh-product-requests` | OTP centralizado + orquestacion de ejecucion (WRITE) |
| 09 | Pago con Tarjeta Debito SIP | 🔵 Negocio | `bs-sip-toh-payments` | Multi-producto + transaccion financiera |
| 10 | Pago con AhorraMas | 🔵 Negocio | `bs-sip-toh-payments` | Multi-producto + transaccion financiera |
| 11 | Pago debito otra entidad | 🔵 Negocio | `bs-sip-toh-payments` | Multi-producto + transaccion financiera |
| 12 | Pase a cuotas | 🟠 Producto | `pd-sip-toh-installments` | Consulta + reestructuracion de transacciones del producto |
| 13 | Aplazalo | 🟠 Sub-Producto | `pd-sip-toh-defer` | Campana: aplazar deudas |
| 14 | Credito Efectivo | 🟠 Sub-Producto | `pd-sip-toh-cash-credit` | Campana: prestamo → cuenta |
| 15 | Efectivo & Maxicash | 🟠 Sub-Producto | `pd-sip-toh-cash-advance` | Campana: prestamo → misma cuenta |
| 16 | Incremento de Linea | 🟠 Sub-Producto | `pd-sip-toh-credit-line` | Campana: incrementar limite |

---

## 3. CONVENCION DE ENDPOINTS

```
/{tipo}-sip-toh-{micro}/{version}/{resources}
```

| Segmento | Descripcion | Ejemplo |
|----------|-------------|---------|
| `{tipo}-sip-toh-{micro}` | ID del microservicio (incluye producto SIP + scope) | `pd-sip-toh-home` |
| `{version}` | Version de la API | `v1` |
| `{resources}` | Recursos REST jerarquicos | `transactions/{id}/details` |

```
GET  .../transactions              # Coleccion (plural)
GET  .../transactions/{id}         # Elemento por ID
GET  .../transactions/{id}/details # Sub-recurso anidado
POST .../simulations               # Accion como sustantivo
```

**Ejemplos:**
```yaml
GET  /pd-sip-toh-home/v1/catalog
GET  /pd-sip-toh-campaigns/v1/campaigns
GET  /pd-sip-toh-installments/v1/plans
POST /bs-sip-toh-payments/v1/debit-card
POST /bs-sip-toh-product-requests/v1/requests/execute
POST /pd-sip-toh-cash-credit/v1/simulations
```

---

## 4. CAPA JOURNEY — 1 Microservicio

> Orquestador de flujos de usuario. No contiene logica de negocio — enruta las solicitudes al MS apropiado segun el journey.

---

### 4.1 `jn-sip-toh-dispatcher` — Dispatcher de Journeys

**Tipo:** Journey (Webflux)
**Proposito:** Entry-point que enruta solicitudes al MS correcto segun el flujo del usuario

**Justificacion:**
- Basado en **Spring WebFlux** para routing non-blocking de alto throughput.
- No contiene logica de negocio — solo enrutamiento inteligente.
- Permite evolucionar las rutas sin modificar los MS individuales.
- Trabaja en conjunto con Apigee: Apigee maneja rate-limiting y seguridad perimetral, el dispatcher maneja routing interno por journey.

**Endpoints (~2):**
```yaml
# El dispatcher actua como reverse proxy/router, no como API REST convencional.
# Los endpoints son internos de health/routing.
GET  /jn-sip-toh-dispatcher/v1/health
POST /jn-sip-toh-dispatcher/v1/route
```

#### Diagrama de flujo en el ecosistema

```mermaid
graph TB
    subgraph user ["👤 Usuario"]
        APP["📱 App SIP"]
    end

    subgraph gateway ["🌐 API Gateway"]
        APIGEE["Apigee<br/>Rate Limit · Auth"]
    end

    subgraph dispatcher ["🟡 jn-sip-toh-dispatcher"]
        ROUTER["WebFlux Router<br/><i>Non-blocking routing<br/>por journey del usuario</i>"]
    end

    subgraph targets ["Microservicios destino"]
        PD["🟠 pd-sip-toh-home"]
        CAMP["🟠 pd-sip-toh-campaigns"]
        EECC["🟠 pd-sip-toh-eecc"]
        PAY["🔵 bs-sip-toh-payments"]
        PIN["🔵 bs-sip-toh-card-change-pin"]
        CVV["🔵 bs-sip-toh-card-cvv-data"]
        MORE["...otros MS"]
    end

    APP --> APIGEE
    APIGEE --> ROUTER
    ROUTER -->|"Journey: Home"| PD
    ROUTER -->|"Journey: Campanas"| CAMP
    ROUTER -->|"Journey: EECC"| EECC
    ROUTER -->|"Journey: Pago"| PAY
    ROUTER -->|"Journey: PIN"| PIN
    ROUTER -->|"Journey: Datos"| CVV

    style dispatcher fill:#fffde7,stroke:#fcc419
    style ROUTER fill:#fcc419,stroke:#f59f00,color:#000
```

**Stack especifico:** Spring Boot 4.0 + WebFlux (NO MVC). Todos los demas MS usan Virtual Threads + MVC.

---

## 5. CAPA DE PRODUCTO — 8 Microservicios

> Exponen informacion del producto Tarjeta de Credito SIP y sus sub-productos financieros derivados de campanas. Los MS de producto (5.1-5.4) son read-heavy y cacheables. Los sub-productos (5.5-5.8) comparten el prefijo `pd` y manejan simulaciones/validaciones directamente; sus ejecuciones pasan por `bs-sip-toh-product-requests` para validacion OTP.

---

### 5.1 `pd-sip-toh-home` — Vista de Producto & Movimientos

**Feature SIP:** #01 Vista producto & movimientos
**Reemplaza:** `ux-toh`, `gw-qproducts-toh`, queries de `ux-qry-toh` (excepto campaigns)

**Justificacion:**
- Es la **pantalla principal (home)** de la Tarjeta SIP — el MS con mayor trafico del ecosistema.
- No puede fusionarse con `pd-sip-toh-eecc` porque movimientos son datos livianos (cache 2min) vs EECC son documentos pesados (cache 30min). Patrones de carga opuestos.
- Los **banners de campanas** los obtiene la app via `pd-sip-toh-campaigns` (MS dedicado).

**Endpoints (6):**
```yaml
GET  /pd-sip-toh-home/v1/catalog
GET  /pd-sip-toh-home/v1/qualification
GET  /pd-sip-toh-home/v1/banks/{type}
GET  /pd-sip-toh-home/v1/transactions
GET  /pd-sip-toh-home/v1/transactions/{id}
GET  /pd-sip-toh-home/v1/transactions/{id}/details
```

#### Diagrama de flujo en el ecosistema

```mermaid
graph TB
    subgraph user ["👤 Usuario abre la App"]
        APP["📱 App SIP"]
    end

    subgraph ms ["🟠 pd-sip-toh-home"]
        EP1["GET /catalog"]
        EP2["GET /transactions"]
        EP3["GET /transactions/{id}"]
        EP4["GET /transactions/{id}/details"]
        EP5["GET /qualification"]
        EP6["GET /banks/{type}"]
    end

    subgraph cache ["Cache"]
        L1["☕ Caffeine L1<br/>Catalog: 10min<br/>Transactions: 2min"]
        L2["🔴 Redis L2<br/>Catalog: 60min<br/>Banks: 24h"]
    end

    subgraph core ["Core Services"]
        CS1["us-core-customer<br/><i>Datos del cliente,<br/>calificacion</i>"]
        CS2["us-component-cache<br/><i>Cache de productos,<br/>catalogo</i>"]
    end

    subgraph downstream ["Navegacion del usuario"]
        NAV1["→ 🔵 bs-sip-toh-payments<br/><i>Tap 'Pagar Tarjeta'</i>"]
        NAV2["→ 🟠 pd-sip-toh-installments<br/><i>Tap 'Pase a Cuotas'</i>"]
        NAV3["→ 🟠 pd-sip-toh-campaigns<br/><i>Tap en banner campana</i>"]
        NAV4["→ 🟠 pd-sip-toh-eecc<br/><i>Tap 'Estado de Cuenta'</i>"]
    end

    APP --> EP1 & EP2

    EP1 & EP5 & EP6 --> L1 --> L2
    EP2 & EP3 & EP4 --> L1

    L2 -->|"Cache miss"| CS1 & CS2

    EP1 -.->|"El usuario navega a"| NAV1 & NAV2 & NAV3 & NAV4

    MONGO[("🍃 sip_home<br/>products_cache<br/>banks_cache")]
    EP1 & EP2 --> MONGO

    style ms fill:#fff3e0,stroke:#ff922b
    style EP1 fill:#ff922b,stroke:#e8590c,color:#fff
    style EP2 fill:#ff922b,stroke:#e8590c,color:#fff
```

**Flujo del usuario:**
1. El usuario abre la app → se llama `GET /catalog` (saldo, deuda, datos producto) + `GET /transactions` (ultimos movimientos)
2. Los banners de campanas los obtiene la app directamente de `pd-sip-toh-campaigns`
3. Desde esta pantalla, el usuario navega a cualquier otro MS del ecosistema
4. `pd-sip-toh-home` es el **hub central de informacion** — todos los flujos de lectura parten desde aqui

---

### 5.2 `pd-sip-toh-eecc` — Estado de Cuenta

**Feature SIP:** #07 Estado de cuenta
**Reemplaza:** `ux-qry-toh-eecc`, `gw-qry-toh-eecc`, `ux-ahorroh`, `gw-qry-ahorroh`

**Justificacion:**
- El EECC es un **dominio financiero regulado** con requerimientos de auditoria y retencion de datos.
- AhorroH se incluye porque es parte del estado financiero de la cuenta (balance de ahorro).
- Tiene picos al **cierre de ciclo de facturacion** — necesita escalamiento independiente.

**Endpoints (8):**
```yaml
GET  /pd-sip-toh-eecc/v1/statements
GET  /pd-sip-toh-eecc/v1/statements/{id}/consolidated
GET  /pd-sip-toh-eecc/v1/statements/{id}/groups
GET  /pd-sip-toh-eecc/v1/statements/{id}/pdf
GET  /pd-sip-toh-eecc/v1/billing-cycles
POST /pd-sip-toh-eecc/v1/savings/balance
POST /pd-sip-toh-eecc/v1/savings/details
POST /pd-sip-toh-eecc/v1/savings/movements
```

#### Diagrama de flujo en el ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Home as 🟠 pd-sip-toh-home
    participant EECC as 🟠 pd-sip-toh-eecc
    participant Redis as 🔴 Redis
    participant CoreAcc as 🏛️ us-core-account
    participant CoreOps as 🏛️ us-core-operation
    participant Mongo as 🍃 MongoDB

    Note over App,Home: 1. Usuario esta en la vista de producto
    App->>Home: GET /pd-sip-toh-home/v1/catalog
    Home-->>App: Catalogo (incluye link a EECC)

    Note over App,EECC: 2. Usuario tap "Estado de Cuenta"
    App->>EECC: GET /pd-sip-toh-eecc/v1/statements
    EECC->>Redis: Check cache (TTL 30min)

    alt Cache hit
        Redis-->>EECC: Cached statements
    else Cache miss
        EECC->>CoreAcc: GET statements data
        CoreAcc-->>EECC: Financial data
        EECC->>Redis: Store in cache
        EECC->>Mongo: Store in sip_eecc (cache collection)
    end

    EECC-->>App: Vista general EECC

    Note over App,EECC: 3. Usuario tap ciclo especifico
    App->>EECC: GET /pd-sip-toh-eecc/v1/statements/{id}/consolidated
    EECC->>CoreAcc: GET consolidated detail
    EECC-->>App: Detalle consolidado

    Note over App,EECC: 4. Usuario tap "Descargar PDF"
    App->>EECC: GET /pd-sip-toh-eecc/v1/statements/{id}/pdf
    EECC->>CoreOps: GET PDF link
    EECC-->>App: URL del PDF

    Note over App,EECC: 5. Usuario consulta AhorroH
    App->>EECC: POST /pd-sip-toh-eecc/v1/savings/balance
    EECC->>CoreAcc: GET savings balance
    EECC-->>App: Balance AhorroH
```

---

### 5.3 `pd-sip-toh-campaigns` — Orquestador de Campanas

**Tipo:** Producto | **NUEVO en v3.3**
**Reemplaza:** Logica de campanas de `ux-qry-toh` (CampaignController, CampaignV2Controller), endpoints `GET /campaigns` de sub-productos

**Justificacion:**
- **Centraliza la logica comun de campanas** que antes estaba distribuida en `ux-product` y en cada sub-producto individualmente.
- Maneja **version gating** (filtrar campanas por version de la app) — patron unico que no pertenece a ningun sub-producto individual.
- Actua como **gateway a sub-productos**: cuando el usuario toca un banner de campana, `pd-sip-toh-campaigns` determina a que sub-producto dirigir y provee la informacion necesaria.
- Evita duplicacion: elegibilidad general, montos pre-calculados y detalle de campanas se resuelven una sola vez aqui, no en cada sub-producto.

**Endpoints (5):**
```yaml
GET  /pd-sip-toh-campaigns/v1/campaigns
GET  /pd-sip-toh-campaigns/v1/campaigns/amounts
GET  /pd-sip-toh-campaigns/v1/campaigns/{code}
GET  /pd-sip-toh-campaigns/v1/campaigns/{code}/details
GET  /pd-sip-toh-campaigns/v1/eligibility
```

#### Diagrama de flujo en el ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Home as 🟠 pd-sip-toh-home
    participant Camp as 🟠 pd-sip-toh-campaigns
    participant CoreAcc as 🏛️ us-core-account
    participant CoreCache as 🏛️ us-component-cache
    participant SubProd as 🟣 Sub-Producto (destino)
    participant Mongo as 🍃 MongoDB

    Note over App,Home: 1. Usuario en vista principal
    App->>Home: GET /pd-sip-toh-home/v1/catalog
    Home-->>App: Catalogo + referencia a campanas

    Note over App,Camp: 2. App solicita campanas activas
    App->>Camp: GET /pd-sip-toh-campaigns/v1/campaigns
    Camp->>CoreAcc: GET campanas vigentes del cliente
    Camp->>CoreCache: GET datos de campana (cache)
    Camp->>Mongo: GET campaigns_cache (sip_campaigns)
    Camp-->>App: Lista de banners: Credito Efectivo, Maxicash, Aplazaloh, Linea

    Note over App,Camp: 3. Usuario tap en banner "Credito Efectivo"
    App->>Camp: GET /pd-sip-toh-campaigns/v1/campaigns/cash-credit
    Camp->>CoreAcc: Verificar elegibilidad general
    Camp-->>App: Detalle campana + elegible: true + ruta a sub-producto

    Note over App,SubProd: 4. App navega al sub-producto
    App->>SubProd: POST /pd-sip-toh-cash-credit/v1/simulations
    SubProd-->>App: Simulacion especifica del sub-producto
```

```mermaid
graph TB
    subgraph trigger ["Vista de Producto"]
        HOME["🟠 pd-sip-toh-home<br/><i>Home con banners</i>"]
    end

    subgraph campaigns ["🟠 pd-sip-toh-campaigns"]
        LIST["GET /campaigns<br/><i>Listar campanas activas</i>"]
        AMOUNTS["GET /campaigns/amounts<br/><i>Montos pre-calculados</i>"]
        DETAIL["GET /campaigns/{code}<br/><i>Detalle de campana</i>"]
        INFO["GET /campaigns/{code}/details<br/><i>Info para sub-producto</i>"]
        ELIG["GET /eligibility<br/><i>Elegibilidad general</i>"]
    end

    subgraph subproducts ["🟠 Sub-Productos (destino, prefijo pd)"]
        CC["pd-sip-toh-cash-credit<br/><i>Credito Efectivo</i>"]
        CA["pd-sip-toh-cash-advance<br/><i>Avance Efectivo</i>"]
        DF["pd-sip-toh-defer<br/><i>Aplazaloh</i>"]
        CL["pd-sip-toh-credit-line<br/><i>Incremento Linea</i>"]
    end

    HOME -->|"Tap banner"| LIST
    LIST --> DETAIL
    DETAIL -->|"cash-credit"| CC
    DETAIL -->|"cash-advance"| CA
    DETAIL -->|"defer"| DF
    DETAIL -->|"credit-line"| CL

    style campaigns fill:#fff3e0,stroke:#ff922b
    style LIST fill:#ff922b,stroke:#e8590c,color:#fff
    style CC fill:#b197fc,stroke:#7950f2,color:#fff
    style CA fill:#b197fc,stroke:#7950f2,color:#fff
    style DF fill:#b197fc,stroke:#7950f2,color:#fff
    style CL fill:#b197fc,stroke:#7950f2,color:#fff
```

**Flujo:**
1. App abre home → obtiene catalogo de `pd-sip-toh-home`
2. App solicita campanas a `pd-sip-toh-campaigns` → recibe banners con tipo de sub-producto
3. Usuario toca banner → `campaigns` provee detalle + elegibilidad general
4. App navega directamente al sub-producto correspondiente para flujo especifico (simulacion, solicitud)

**Patron de campana centralizado:**
- Antes: cada sub-producto tenia su propio `GET /campaigns` → logica duplicada
- Ahora: `pd-sip-toh-campaigns` centraliza listing, version gating, elegibilidad general
- Cada sub-producto mantiene su logica especifica (simulations, requests, validations)

---

### 5.4 `pd-sip-toh-installments` — Pase a Cuotas

**Feature SIP:** #12 Pase a cuotas
**Reemplaza:** Queries de `ux-qry-toh` (installment-plans, quota), `gw-cmd-toh` (installment-plan)

**Movido de Negocio a Producto en v3.4** — Pase a cuotas es consulta + reestructuracion de transacciones del producto, no una transaccion financiera cross-product.

**Justificacion:**
- Es Producto porque **opera sobre transacciones existentes del producto** y permite reestructurarlas en cuotas. Es una funcionalidad intrinseca del producto de credito, no un flujo transaccional cross-product.
- No es Sub-Producto porque **NO se activa por campanas/banners**. El usuario selecciona directamente un movimiento.
- No puede fusionarse con `bs-sip-toh-payments` porque "pagar mi deuda" ≠ "restructurar una compra".

**Endpoints (8):**
```yaml
POST /pd-sip-toh-installments/v1/plans
GET  /pd-sip-toh-installments/v1/plans/{id}
GET  /pd-sip-toh-installments/v1/plans/{id}/details
GET  /pd-sip-toh-installments/v1/eligible-transactions
GET  /pd-sip-toh-installments/v1/eligible-transactions/{id}
POST /pd-sip-toh-installments/v1/simulations
GET  /pd-sip-toh-installments/v1/quotas
GET  /pd-sip-toh-installments/v1/payment-details
```

#### Diagrama de flujo en el ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Home as 🟠 pd-sip-toh-home
    participant Install as 🟠 pd-sip-toh-installments
    participant CoreAcc as 🏛️ us-core-account
    participant CoreOps as 🏛️ us-core-operation
    participant Mongo as 🍃 MongoDB

    Note over App,Home: 1. Usuario ve sus movimientos
    App->>Home: GET /pd-sip-toh-home/v1/transactions
    Home-->>App: Lista de movimientos recientes

    Note over App,Install: 2. Tap "Pase a Cuotas"
    App->>Install: GET /pd-sip-toh-installments/v1/eligible-transactions
    Install->>CoreAcc: GET transacciones elegibles
    CoreAcc-->>Install: Compras que pueden convertirse
    Install-->>App: Lista de compras elegibles

    Note over App,Install: 3. Selecciona una compra
    App->>Install: GET /pd-sip-toh-installments/v1/eligible-transactions/{id}
    Install->>CoreAcc: GET detalle de la compra
    Install-->>App: Detalle + opciones de cuotas

    Note over App,Install: 4. Simula plan
    App->>Install: POST /pd-sip-toh-installments/v1/simulations
    Install->>CoreOps: Calcular cuotas (3, 6, 12 meses)
    CoreOps-->>Install: Planes con montos e intereses
    Install-->>App: Planes simulados

    Note over App,Install: 5. Confirma plan (idempotent)
    App->>Install: POST /pd-sip-toh-installments/v1/plans<br/>X-Idempotency-Key: idem-xyz
    Install->>CoreOps: CREATE installment plan
    CoreOps-->>Install: Plan created
    Install->>Mongo: INSERT installment_plan + idempotency
    Install-->>App: 200 OK — Plan de cuotas creado
```

---

---

> **Sub-Productos (5.5-5.8):** Productos financieros derivados de campanas. Comparten prefijo `pd` con los MS de producto. Sus simulaciones/validaciones son accesibles directamente; las ejecuciones pasan por `bs-sip-toh-product-requests` para validacion OTP.

---

### 5.5 `pd-sip-toh-cash-credit` — Credito Efectivo

**Tipo:** Producto (sub-producto)

**Feature SIP:** #14 Credito Efectivo
**Reemplaza:** `gw-cmd-toh` (cash-credit, bank-account, sending-info)

**Justificacion:**
- Es un producto financiero: **prestamo en base a linea de credito → dinero a cuenta interna o externa**.
- No puede fusionarse con `pd-sip-toh-cash-advance` porque Credito Efectivo involucra **validacion de cuentas bancarias externas** (routing, banco destino). Cash-advance deposita en la misma cuenta.
- Es el **Sub-Producto mas grande** (6 endpoints) con flujo propio completo.

**Endpoints (6):**
```yaml
POST /pd-sip-toh-cash-credit/v1/requests
POST /pd-sip-toh-cash-credit/v1/simulations
GET  /pd-sip-toh-cash-credit/v1/validations
POST /pd-sip-toh-cash-credit/v1/bank-accounts/validate
POST /pd-sip-toh-cash-credit/v1/bank-accounts/details
POST /pd-sip-toh-cash-credit/v1/sending-info
```

#### Diagrama de flujo en el ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Camp as 🟠 pd-sip-toh-campaigns
    participant CC as 🟠 pd-sip-toh-cash-credit
    participant CoreAcc as 🏛️ us-core-account
    participant CoreOps as 🏛️ us-core-operation
    participant CoreNotif as 🏛️ us-component-notification
    participant Mongo as 🍃 MongoDB
    participant PubSub as ☁️ Pub/Sub

    Note over App,Camp: 1. Banner de campana via campaigns MS
    App->>Camp: GET /pd-sip-toh-campaigns/v1/campaigns
    Camp-->>App: Banner "Credito Efectivo hasta S/10,000"

    Note over App,CC: 2. Tap en banner → Flujo Credito Efectivo
    App->>CC: GET /pd-sip-toh-cash-credit/v1/validations
    CC->>CoreAcc: Verificar elegibilidad + linea disponible
    CC-->>App: Elegible, linea: S/10,000

    Note over App,CC: 3. Selecciona monto y cuenta destino
    App->>CC: POST /pd-sip-toh-cash-credit/v1/bank-accounts/validate
    CC->>CoreOps: Validar cuenta bancaria destino
    CC-->>App: Cuenta valida (Banco XYZ, ***1234)

    App->>CC: POST /pd-sip-toh-cash-credit/v1/simulations
    CC->>CoreOps: Simular credito (monto, plazo, tasa)
    CC-->>App: Cuota mensual: S/450, Total: S/5,400

    Note over App,CC: 4. Confirma solicitud (idempotent)
    App->>CC: POST /pd-sip-toh-cash-credit/v1/requests<br/>X-Idempotency-Key: idem-cc-789
    CC->>CoreOps: CREATE credit disbursement
    CoreOps-->>CC: Disbursement initiated

    CC->>Mongo: INSERT credit_transaction + idempotency + outbox
    CC->>CoreNotif: POST send confirmation email
    CC-->>App: 200 OK — Credito aprobado, desembolso en proceso

    Mongo-->>PubSub: "CreditDisbursed" event (Change Stream)
```

---

### 5.6 `pd-sip-toh-cash-advance` — Avance de Efectivo (Maxicash)

**Tipo:** Producto (sub-producto)

**Feature SIP:** #15 Disposicion de efectivo & Maxicash
**Reemplaza:** `gw-cmd-toh` (cash-advance)

**Justificacion:**
- Producto distinto: dinero a la **misma cuenta** del usuario. No requiere validacion de cuentas externas.
- Tiene **campanas y tasas propias** diferentes a Credito Efectivo.

**Endpoints (3):**
```yaml
POST /pd-sip-toh-cash-advance/v1/requests
POST /pd-sip-toh-cash-advance/v1/simulations
GET  /pd-sip-toh-cash-advance/v1/options
```

#### Diagrama de flujo en el ecosistema

```mermaid
graph TB
    subgraph trigger ["Trigger"]
        CAMP["🟠 pd-sip-toh-campaigns<br/>Banner: 'Maxicash disponible'"]
    end

    subgraph ms ["🟠 pd-sip-toh-cash-advance"]
        OPTS["GET /options<br/><i>Montos y plazos</i>"]
        SIM["POST /simulations<br/><i>Calcular cuota</i>"]
        REQ["POST /requests<br/><i>Solicitar avance<br/>(idempotent)</i>"]
    end

    subgraph core ["Core Services"]
        CS_ACC["us-core-account<br/><i>Linea disponible,<br/>elegibilidad</i>"]
        CS_OPS["us-core-operation<br/><i>Crear desembolso,<br/>simular cuotas</i>"]
        CS_NOTIF["us-component-notification<br/><i>Confirmar operacion</i>"]
    end

    subgraph infra_ms ["Infraestructura"]
        MONGO[("🍃 sip_cash_advance<br/>advance_transactions<br/>idempotency_keys<br/>outbox_events")]
        REDIS[("🔴 Redis<br/>Distributed Lock")]
        PUBSUB["☁️ Pub/Sub<br/>CashAdvanceCompleted"]
    end

    CAMP -->|"Tap banner"| OPTS
    OPTS --> CS_ACC
    SIM --> CS_OPS
    REQ --> CS_OPS & CS_NOTIF
    REQ --> MONGO & REDIS
    MONGO -->|"Change Stream"| PUBSUB

    style ms fill:#fff3e0,stroke:#ff922b
    style REQ fill:#e8590c,stroke:#c92a2a,color:#fff
    style SIM fill:#e8590c,stroke:#c92a2a,color:#fff
```

**Flujo:** Banner via campaigns → ver opciones → simular → solicitar (idempotent). Dinero deposita en la misma cuenta.

---

### 5.7 `pd-sip-toh-defer` — Aplazaloh

**Tipo:** Producto (sub-producto)

**Feature SIP:** #13 Aplazalo
**Reemplaza:** `gw-cmd-toh` (defer/reschedule)

**Justificacion:**
- Es **Sub-Producto (campana)**, no Negocio. Se activa por banner, no por accion directa del usuario sobre movimientos.
- La diferencia con Pase a Cuotas: "convertir una compra a cuotas" (Producto) ≠ "aplazar una deuda completa" (Sub-Producto con reglas de campana).

**Endpoints (5):**
```yaml
POST /pd-sip-toh-defer/v1/reschedules
POST /pd-sip-toh-defer/v1/simulations
GET  /pd-sip-toh-defer/v1/options
GET  /pd-sip-toh-defer/v1/eligible-transactions
GET  /pd-sip-toh-defer/v1/eligible-transactions/{id}
```

#### Diagrama de flujo en el ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Camp as 🟠 pd-sip-toh-campaigns
    participant Defer as 🟠 pd-sip-toh-defer
    participant CoreAcc as 🏛️ us-core-account
    participant CoreOps as 🏛️ us-core-operation
    participant Mongo as 🍃 MongoDB

    Note over App,Camp: Banner "Aplaza tu deuda"
    App->>Camp: GET /pd-sip-toh-campaigns/v1/campaigns
    Camp-->>App: Banner Aplazaloh

    App->>Defer: GET /pd-sip-toh-defer/v1/options
    Defer->>CoreAcc: GET opciones de diferido
    Defer-->>App: Plazos: 3, 6, 12 meses

    App->>Defer: GET /pd-sip-toh-defer/v1/eligible-transactions
    Defer->>CoreAcc: GET deudas elegibles
    Defer-->>App: Lista de deudas aplazables

    App->>Defer: POST /pd-sip-toh-defer/v1/simulations
    Defer->>CoreOps: Simular reprogramacion
    Defer-->>App: Nueva cuota: S/180/mes x 12 meses

    App->>Defer: POST /pd-sip-toh-defer/v1/reschedules<br/>X-Idempotency-Key: idem-def-456
    Defer->>CoreOps: CREATE reschedule
    Defer->>Mongo: INSERT defer_transaction + idempotency
    Defer-->>App: 200 OK — Deuda aplazada
```

---

### 5.8 `pd-sip-toh-credit-line` — Incremento de Linea

**Tipo:** Producto (sub-producto)

**Feature SIP:** #16 Incremento de Linea
**Reemplaza:** `gw-cmd-toh` (credit-line)

**Justificacion:**
- No involucra desembolso de dinero — es un **cambio de limite** crediticio. Bounded context diferente a Cash Credit y Cash Advance.
- Las campanas de incremento son las mas **variables** (dependen del scoring del cliente, temporada, politica crediticia). MS independiente permite activar/desactivar sin afectar otros.

**Endpoints (3):**
```yaml
POST /pd-sip-toh-credit-line/v1/requests
POST /pd-sip-toh-credit-line/v1/simulations
GET  /pd-sip-toh-credit-line/v1/eligibility
```

#### Diagrama de flujo en el ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Camp as 🟠 pd-sip-toh-campaigns
    participant CL as 🟠 pd-sip-toh-credit-line
    participant CoreAcc as 🏛️ us-core-account
    participant CoreOps as 🏛️ us-core-operation
    participant Mongo as 🍃 MongoDB

    Note over App,Camp: Banner "Aumenta tu linea"
    App->>Camp: GET /pd-sip-toh-campaigns/v1/campaigns
    Camp-->>App: Banner Incremento de Linea

    App->>CL: GET /pd-sip-toh-credit-line/v1/eligibility
    CL->>CoreAcc: Verificar scoring + linea actual
    CoreAcc-->>CL: Elegible. Linea actual: S/5,000. Oferta: S/10,000
    CL-->>App: Eligible + monto ofertado

    App->>CL: POST /pd-sip-toh-credit-line/v1/simulations
    CL->>CoreOps: Simular incremento
    CL-->>App: Nueva linea: S/10,000

    App->>CL: POST /pd-sip-toh-credit-line/v1/requests<br/>X-Idempotency-Key: idem-cl-789
    CL->>CoreOps: CREATE credit line increment
    CL->>Mongo: INSERT credit_line_request + idempotency
    CL-->>App: 200 OK — Linea incrementada
```

---

## 6. CAPA DE NEGOCIO — 6 Microservicios

> Flujos que involucran 1+ productos/dominios + logica de negocio transaccional. Write-heavy, requieren idempotency y/o distributed locks. Incluye operaciones sobre la tarjeta que implican seguridad (OTP, encryption, PCI-DSS).

---

### 6.1 `bs-sip-toh-payments` — Pagos

**Features SIP:** #09, #10, #11 (Pago con Debito, AhorraMas, Otra Entidad)
**Reemplaza:** `ux-cmd-toh` (pagos), `ux-payment-toh`, `gw-cmd-toh` (pagos), `domain-payment-toh`

**Justificacion:**
- **Flujo mas critico del sistema.** Involucra: Tarjeta de Credito (destino) + fuente de fondos (Debito/AhorraMas/Externa) + validaciones + transaccion. Multi-producto por definicion.
- Los 3 tipos de pago comparten la misma orquestacion, solo difieren en fuente de fondos.
- Patrones unicos: idempotency obligatorio, distributed lock por usuario, outbox events.

**Endpoints (6):**
```yaml
POST /bs-sip-toh-payments/v1/debit-card
POST /bs-sip-toh-payments/v1/ahorramas
POST /bs-sip-toh-payments/v1/external-debit
GET  /bs-sip-toh-payments/v1/accounts
GET  /bs-sip-toh-payments/v1/debit/confirmations/{orderNumber}
POST /bs-sip-toh-payments/v1/validations/next-step
```

#### Diagrama de flujo en el ecosistema — Happy Path completo

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Home as 🟠 pd-sip-toh-home
    participant Pay as 🔵 bs-sip-toh-payments
    participant CoreUser as 🏛️ us-core-user
    participant CoreAcc as 🏛️ us-core-account
    participant CoreOps as 🏛️ us-core-operation
    participant Redis as 🔴 Redis
    participant Mongo as 🍃 MongoDB
    participant PubSub as ☁️ Pub/Sub

    Note over App,Home: 1. Vista de producto
    App->>Home: GET /pd-sip-toh-home/v1/catalog
    Home-->>App: Deuda del mes: S/2,000 · Minimo: S/100

    Note over App,Pay: 2. Usuario tap "Pagar Tarjeta"
    App->>Pay: GET /bs-sip-toh-payments/v1/accounts
    Pay->>CoreAcc: GET cuentas disponibles
    CoreAcc-->>Pay: Tarjeta Debito (S/1,500), AhorraMas (S/800)
    Pay-->>App: Metodos de pago

    Note over App,Pay: 3. Selecciona Tarjeta Debito + monto
    App->>Pay: POST /bs-sip-toh-payments/v1/validations/next-step
    Pay->>CoreAcc: Validar deuda, saldo, pago en proceso
    CoreAcc-->>Pay: OK
    Pay-->>App: Validacion OK → Continuar

    Note over App,Pay: 4. Confirma → OTP
    App->>Pay: Solicitar OTP
    Pay->>CoreUser: Generate OTP (directo)
    CoreUser-->>App: OTP enviado SMS

    Note over App,Pay: 5. Ejecutar pago (idempotent)
    App->>Pay: POST /bs-sip-toh-payments/v1/debit-card<br/>X-Idempotency-Key: idem-abc-123

    Pay->>Mongo: Check idempotency_keys("idem-abc-123")
    Mongo-->>Pay: Not found (new request)

    Pay->>Redis: SETNX lock:payment:user-456 (30s)
    Redis-->>Pay: OK (locked)

    Pay->>CoreUser: Validate OTP (directo)
    CoreUser-->>Pay: OTP valido

    Pay->>CoreAcc: POST payment (encrypted)
    CoreAcc-->>Pay: Payment OK

    Note over Pay,Mongo: MongoDB ACID Transaction
    Pay->>Mongo: INSERT payment_transactions
    Pay->>Mongo: INSERT idempotency_keys (TTL 24h)
    Pay->>Mongo: INSERT outbox_events
    Pay->>Mongo: COMMIT

    Pay->>Redis: DEL lock
    Pay-->>App: 200 OK — Constancia de pago

    Note over Mongo,PubSub: Async (~50ms) Change Stream
    Mongo-->>PubSub: "PaymentCompleted" event

    Pay->>CoreOps: POST send notification (via us-component-notification)
```

---

### 6.2 `bs-sip-toh-product-requests` — Validacion OTP para Sub-Productos

**Tipo:** Negocio | **NUEVO en v3.4**
**Proposito:** Centraliza la validacion OTP y orquestacion de ejecucion para TODAS las solicitudes de sub-productos (cash-credit, cash-advance, defer, credit-line).

**Justificacion:**
- Separa la **lectura de campanas** (`pd-sip-toh-campaigns`, capa Producto) de la **ejecucion transaccional con OTP** (capa Negocio).
- Centraliza la logica de OTP que antes se duplicaba en cada sub-producto individualmente.
- Un solo punto de aplicacion de idempotency + distributed lock para todas las solicitudes de sub-productos.
- **Simulaciones y validaciones** siguen siendo accesibles directamente en cada `pd-sip-toh-{sub-producto}` (sin OTP, sin hops adicionales).
- Solo las **ejecuciones** (requests) pasan por este MS para validacion OTP y posterior delegacion.

**Endpoints (5):**
```yaml
POST /bs-sip-toh-product-requests/v1/requests/initiate
POST /bs-sip-toh-product-requests/v1/requests/execute
GET  /bs-sip-toh-product-requests/v1/eligibility/{subProductCode}
GET  /bs-sip-toh-product-requests/v1/requests/{requestId}
POST /bs-sip-toh-product-requests/v1/otp
```

#### Flujos OTP soportados

| Codigo OTP | Sub-Producto destino | Descripcion |
|-----------|---------------------|-------------|
| `TOH_CREDIT_CASH_FLOW` | pd-sip-toh-cash-credit | Credito Efectivo |
| `TOH_DISEF_MAXICASH_FLOW` | pd-sip-toh-cash-advance | Avance de Efectivo / Maxicash |
| `TOH_DISEF_FLOW` | pd-sip-toh-defer | Aplazaloh / reschedule |
| `TOH_CREDIT_LINE_INCREASE_FLOW` | pd-sip-toh-credit-line | Incremento de Linea |

#### Diagrama de flujo — Solicitud de Credito Efectivo (ejemplo)

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Camp as 🟠 pd-sip-toh-campaigns
    participant CC as 🟠 pd-sip-toh-cash-credit
    participant PREQ as 🔵 bs-sip-toh-product-requests
    participant CoreUser as 🏛️ us-core-user
    participant CoreAcc as 🏛️ us-core-account
    participant Mongo as 🍃 MongoDB
    participant Redis as 🔴 Redis

    Note over App,Camp: 1. Navegar campanas (READ, sin OTP)
    App->>Camp: GET /pd-sip-toh-campaigns/v1/campaigns
    Camp-->>App: Banner "Credito Efectivo hasta S/10,000"

    Note over App,CC: 2. Simular (READ, directo al sub-producto)
    App->>CC: POST /pd-sip-toh-cash-credit/v1/simulations
    CC->>CoreAcc: Simular credito (monto, plazo, tasa)
    CC-->>App: Cuota: S/450/mes, Total: S/5,400

    Note over App,PREQ: 3. Iniciar solicitud (WRITE, requiere OTP)
    App->>PREQ: POST /bs-sip-toh-product-requests/v1/requests/initiate
    PREQ->>CoreAcc: Verificar elegibilidad + limites
    PREQ-->>App: { requestId, requiresOtp: true }

    Note over App,PREQ: 4. Generar OTP
    App->>PREQ: POST /bs-sip-toh-product-requests/v1/otp
    PREQ->>CoreUser: Generate OTP (TOH_CREDIT_CASH_FLOW)
    CoreUser-->>App: OTP enviado por SMS

    Note over App,PREQ: 5. Ejecutar con OTP (idempotent)
    App->>PREQ: POST /bs-sip-toh-product-requests/v1/requests/execute<br/>X-Idempotency-Key: idem-pr-789
    PREQ->>Mongo: Check idempotency_keys
    PREQ->>Redis: SETNX lock:product-request:user-456:cash-credit (30s)
    PREQ->>CoreUser: Validate OTP
    CoreUser-->>PREQ: OTP valido

    Note over PREQ,CC: 6. Delegar ejecucion al sub-producto
    PREQ->>CC: POST /pd-sip-toh-cash-credit/v1/requests (interno)
    CC->>CoreAcc: CREATE credit disbursement
    CC->>Mongo: INSERT credit_transaction + outbox
    CC-->>PREQ: 200 OK

    PREQ->>Mongo: INSERT product_request_transaction + idempotency
    PREQ->>Redis: DEL lock
    PREQ-->>App: 200 OK — Credito aprobado, desembolso en proceso
```

#### Relacion con pd-sip-toh-campaigns

```mermaid
graph LR
    subgraph read ["🟠 Lectura (Producto)"]
        CAMP["pd-sip-toh-campaigns<br/><i>Listar campanas<br/>Elegibilidad general<br/>Version gating</i>"]
    end

    subgraph write ["🔵 Ejecucion (Negocio)"]
        PREQ["bs-sip-toh-product-requests<br/><i>OTP validate<br/>Idempotency + Lock<br/>Orquestar ejecucion</i>"]
    end

    subgraph products ["🟠 Sub-Productos"]
        CC["pd-sip-toh-cash-credit"]
        CA["pd-sip-toh-cash-advance"]
        DF["pd-sip-toh-defer"]
        CL["pd-sip-toh-credit-line"]
    end

    CAMP -.->|"Info de campana<br/>(READ)"| products
    PREQ -->|"Ejecutar post-OTP<br/>(WRITE)"| products

    style CAMP fill:#ff922b,stroke:#e8590c,color:#fff
    style PREQ fill:#339af0,stroke:#1c7ed6,color:#fff
```

**Stack:** Spring Boot 4.0 + MVC + Virtual Threads (NO WebFlux).

---

### 6.3 `bs-sip-toh-activation` — Activacion / Bloqueo

**Feature SIP:** #02 Activacion
**Reemplaza:** Operation de `ux-cmd-toh`, `gw-cmd-toh` (operation)

**Justificacion:**
- Es Negocio porque involucra **cambio de estado irreversible** en el core bancario (inactiva → activa, activa → bloqueada).
- No puede fusionarse con `bs-sip-toh-card-config` porque activar/bloquear es irreversible, config de permisos es reversible.
- Tiene **logica de elegibilidad propia**: puede activarse? tiene transacciones en proceso?

**Endpoints (4):**
```yaml
POST /bs-sip-toh-activation/v1/activate
POST /bs-sip-toh-activation/v1/block
POST /bs-sip-toh-activation/v1/operations
GET  /bs-sip-toh-activation/v1/cards/review
```

#### Diagrama de flujo en el ecosistema

```mermaid
graph TB
    subgraph user ["👤 Usuario recibe tarjeta fisica"]
        APP["📱 App SIP"]
    end

    subgraph ms ["🔵 bs-sip-toh-activation"]
        REVIEW["GET /cards/review<br/><i>Ver tarjetas pendientes<br/>de activacion</i>"]
        ACTIVATE["POST /activate<br/><i>Activar tarjeta fisica<br/>(irreversible)</i>"]
        BLOCK["POST /block<br/><i>Bloquear tarjeta<br/>(reportar robo/perdida)</i>"]
        OPS["POST /operations<br/><i>Operacion generica<br/>sobre tarjeta</i>"]
    end

    subgraph core ["Core Services"]
        CS_CUST["us-core-customer<br/><i>Validar elegibilidad<br/>del cliente</i>"]
        CS_ACC["us-core-account<br/><i>Cambiar estado<br/>de la tarjeta</i>"]
        CS_NOTIF["us-component-notification<br/><i>Enviar confirmacion<br/>de activacion/bloqueo</i>"]
    end

    APP -->|"1. Ver tarjetas"| REVIEW
    REVIEW --> CS_CUST
    REVIEW -->|"Lista de tarjetas"| APP

    APP -->|"2a. Activar"| ACTIVATE
    ACTIVATE --> CS_CUST
    ACTIVATE --> CS_ACC
    ACTIVATE --> CS_NOTIF
    ACTIVATE -->|"Tarjeta activa"| APP

    APP -->|"2b. Bloquear"| BLOCK
    BLOCK --> CS_ACC
    BLOCK --> CS_NOTIF
    BLOCK -->|"Tarjeta bloqueada"| APP

    MONGO[("🍃 sip_activation<br/>activation_operations_log")]
    ACTIVATE & BLOCK --> MONGO

    style ms fill:#d0ebff,stroke:#339af0
    style ACTIVATE fill:#339af0,stroke:#1c7ed6,color:#fff
    style BLOCK fill:#339af0,stroke:#1c7ed6,color:#fff
```

---

### 6.4 `bs-sip-toh-card-change-pin` — Cambio de PIN

**Feature SIP:** #04 Cambio de PIN
**Reemplaza:** `ux-operations-toh`, `domain-operations-toh` (PIN change)

**Justificacion:**
- Es Negocio porque involucra **info tarjeta + logica para mostrar data sensible** (Diego). Proceso: OTP → descifrar → nuevo PIN encriptado → enviar al core.
- No puede fusionarse con `bs-sip-toh-card-cvv-data` porque card-cvv-data es **lectura** (ver datos), PIN es **escritura** (cambiar PIN). Un fallo en PIN no debe afectar disponibilidad de ver datos.
- **Brute-force protection propia**: Max 3 intentos / 24h con TTL en MongoDB.

**Endpoints (2):**
```yaml
POST /bs-sip-toh-card-change-pin/v1/changes
POST /bs-sip-toh-card-change-pin/v1/validations
```

#### Diagrama de flujo en el ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Pin as 🔵 bs-sip-toh-card-change-pin
    participant CoreUser as 🏛️ us-core-user
    participant CoreCache as 🏛️ us-component-cache
    participant Mongo as 🍃 MongoDB

    Note over App: Usuario tap "Cambiar PIN"

    App->>Pin: POST /bs-sip-toh-card-change-pin/v1/validations
    Pin->>CoreCache: Obtener datos de la tarjeta
    Pin->>Mongo: Check pin_attempts (< 3 en 24h?)

    alt Max intentos alcanzado
        Mongo-->>Pin: 3 intentos en 24h
        Pin-->>App: 429 — Maximo intentos. Reintente en 24h.
    end

    Pin-->>App: Elegible para cambio

    Note over App: Verificacion OTP
    App->>Pin: Solicitar OTP
    Pin->>CoreUser: Generate OTP (directo)
    CoreUser-->>App: OTP enviado

    App->>Pin: POST /bs-sip-toh-card-change-pin/v1/changes<br/>+ codigo OTP + nuevo PIN (RSA+AES encrypted)
    Pin->>CoreUser: Validate OTP (directo)
    CoreUser-->>Pin: OTP valido

    Note over Pin: Descifrar nuevo PIN<br/>Re-encriptar para core

    Pin->>CoreUser: POST change PIN (encrypted)
    CoreUser-->>Pin: PIN changed OK

    Pin->>Mongo: INSERT pin_change_log
    Pin->>Mongo: INCREMENT pin_attempts (TTL 24h)
    Pin-->>App: 200 OK — PIN cambiado exitosamente
```

---

### 6.5 `bs-sip-toh-card-config` — Configuracion de Tarjeta

**Feature SIP:** #03 Configuracion de permisos/botones
**Reemplaza:** Config de `ux-cmd-toh`, `gw-cmd-toh`

**Justificacion:**
- Es Negocio porque involucra **escritura de configuracion** en el core bancario via POST. Modifica el estado de la tarjeta (permisos activos/inactivos).
- Son **toggles reversibles** (internet on/off, extranjero on/off). No requiere OTP ni encryption.
- No puede fusionarse con `bs-sip-toh-activation` porque activar/bloquear es irreversible — config de permisos es reversible.

**Endpoints (3):**
```yaml
GET  /bs-sip-toh-card-config/v1/permissions
POST /bs-sip-toh-card-config/v1/permissions
GET  /bs-sip-toh-card-config/v1/permissions/check
```

#### Diagrama de flujo en el ecosistema

```mermaid
graph TB
    subgraph user ["👤 Usuario en configuracion de tarjeta"]
        APP["📱 App SIP"]
    end

    subgraph ms ["🔵 bs-sip-toh-card-config"]
        GET_PERMS["GET /permissions<br/><i>Consultar permisos actuales</i>"]
        POST_PERMS["POST /permissions<br/><i>Actualizar permisos</i>"]
        CHECK["GET /permissions/check<br/><i>Verificar config aplicada</i>"]
    end

    subgraph core ["Core Services"]
        CS_CUST["us-core-customer<br/><i>Obtener datos tarjeta<br/>para mostrar opciones</i>"]
        CS_CACHE["us-component-cache<br/><i>Config actual del producto</i>"]
    end

    APP -->|"1. Entra a Config"| GET_PERMS
    GET_PERMS -->|"Consulta"| CS_CUST & CS_CACHE
    GET_PERMS -->|"Responde"| APP

    APP -->|"2. Toggle permiso"| POST_PERMS
    POST_PERMS -->|"Actualiza en core"| CS_CUST
    POST_PERMS -->|"Responde OK"| APP

    APP -->|"3. Verifica"| CHECK
    CHECK -->|"Confirma"| CS_CACHE

    MONGO[("🍃 sip_card_config<br/>config_change_log")]
    POST_PERMS --> MONGO

    style ms fill:#d0ebff,stroke:#339af0
    style GET_PERMS fill:#339af0,stroke:#1c7ed6,color:#fff
    style POST_PERMS fill:#339af0,stroke:#1c7ed6,color:#fff
```

**Flujo:** Consultar permisos → usuario activa/desactiva toggle → aplicar cambio → verificar. Sin OTP, sin encryption, sin locks.

---

### 6.6 `bs-sip-toh-card-cvv-data` — Datos de Tarjeta (CVV)

**Features SIP:** #05 Ver datos tarjeta titular, #06 Ver datos tarjeta adicionales
**Reemplaza:** `ux-details-toh`, `domain-details-toh`

**Justificacion:**
- Maneja datos **PCI-DSS sensibles** (numero, CVV, fecha). Aislarlos minimiza la superficie de ataque.
- Es Negocio porque requiere **OTP previo obligatorio** y **encryption RSA+AES** — no es una simple consulta de producto.
- Datos **NUNCA se cachean** — perfil de performance diferente a todos los demas MS de Producto.

**Endpoints (4):**
```yaml
POST /bs-sip-toh-card-cvv-data/v1/cards/data
GET  /bs-sip-toh-card-cvv-data/v1/cards/{id}/details
GET  /bs-sip-toh-card-cvv-data/v1/customers
GET  /bs-sip-toh-card-cvv-data/v1/customers/validation
```

#### Diagrama de flujo en el ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant CVV as 🔵 bs-sip-toh-card-cvv-data
    participant CoreUser as 🏛️ us-core-user
    participant CoreCust as 🏛️ us-core-customer
    participant CoreAcc as 🏛️ us-core-account
    participant Mongo as 🍃 MongoDB

    Note over App: Usuario tap "Ver datos de mi tarjeta"

    App->>CVV: GET /bs-sip-toh-card-cvv-data/v1/customers/validation
    CVV->>CoreCust: Validar elegibilidad del cliente
    CoreCust-->>CVV: OK / No elegible
    CVV-->>App: Validacion result

    Note over App: Se requiere verificacion OTP
    App->>CVV: Solicitar OTP
    CVV->>CoreUser: Generate OTP (directo)
    CoreUser-->>App: OTP enviado por SMS

    App->>CVV: POST /bs-sip-toh-card-cvv-data/v1/cards/data<br/>+ codigo OTP
    CVV->>CoreUser: Validate OTP (directo)
    CoreUser-->>CVV: OTP valido

    CVV->>CoreAcc: GET card data (encrypted)
    CoreAcc-->>CVV: Datos encriptados del core

    Note over CVV: Descifrar datos del core<br/>Re-encriptar con RSA+AES<br/>para el cliente

    CVV->>Mongo: Log audit trail (sip_card_cvv)
    CVV-->>App: Datos tarjeta encriptados RSA+AES

    Note over App: App descifra y muestra<br/>Numero, CVV, Fecha<br/>Datos NO cacheados en ningun nivel
```

---

## 7. INTEGRACION CON CORE SERVICES — Mapa por MS

Cada MS invoca directamente los core services que necesita segun su dominio:

#### Capa Producto (8 MS) → Core Services

```mermaid
graph LR
    subgraph producto ["🟠 Producto"]
        P1["home"]
        P2["eecc"]
        P3["campaigns"]
        P4["installments"]
        P5["cash-credit"]
        P6["cash-advance"]
        P7["defer"]
        P8["credit-line"]
    end

    subgraph core ["Core Services"]
        CUST["us-core-customer"]
        ACC["us-core-account"]
        OPS["us-core-operation"]
        WORK["us-core-worker"]
        NOTIF["us-component-notification"]
        CACHE["us-component-cache"]
    end

    P1 --> CUST & CACHE
    P2 --> ACC & OPS
    P2 -.-> WORK
    P3 --> ACC & CACHE
    P4 --> ACC & OPS
    P5 --> ACC & OPS & NOTIF
    P6 --> ACC & OPS & NOTIF
    P7 --> ACC & OPS
    P8 --> ACC & OPS

    style P1 fill:#ff922b,stroke:#e8590c,color:#fff
    style P2 fill:#ff922b,stroke:#e8590c,color:#fff
    style P3 fill:#ff922b,stroke:#e8590c,color:#fff
    style P4 fill:#ff922b,stroke:#e8590c,color:#fff
    style P5 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P6 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P7 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P8 fill:#e8590c,stroke:#c92a2a,color:#fff
```

#### Capa Negocio (6 MS) → Core Services

```mermaid
graph LR
    subgraph negocio ["🔵 Negocio"]
        B1["payments"]
        B2["product-requests"]
        B3["activation"]
        B4["card-change-pin"]
        B5["card-config"]
        B6["card-cvv-data"]
    end

    subgraph core ["Core Services"]
        CUST["us-core-customer"]
        ACC["us-core-account"]
        OPS["us-core-operation"]
        USER["us-core-user"]
        NOTIF["us-component-notification"]
        CACHE["us-component-cache"]
    end

    B1 --> ACC & OPS & USER & NOTIF
    B2 --> ACC & USER & NOTIF
    B3 --> CUST & ACC & NOTIF
    B4 --> USER & CACHE
    B5 --> CUST & CACHE
    B6 --> CUST & ACC & USER

    style B1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B3 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B4 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B5 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B6 fill:#339af0,stroke:#1c7ed6,color:#fff
```

> **Nota:** Labels usan nombre corto. Nombre completo: `pd-sip-toh-{nombre}` / `bs-sip-toh-{nombre}`.

| Core Service | Usado por | Proposito |
|-------------|----------|-----------|
| `us-core-customer` | pd-sip-toh-home, bs-sip-toh-card-config, bs-sip-toh-card-cvv-data, bs-sip-toh-activation | Datos del cliente, validacion, elegibilidad |
| `us-core-account` | pd-sip-toh-eecc, pd-sip-toh-campaigns, pd-sip-toh-installments, pd-sip-toh-cash-credit, pd-sip-toh-cash-advance, pd-sip-toh-defer, pd-sip-toh-credit-line, bs-sip-toh-card-cvv-data, bs-sip-toh-payments, bs-sip-toh-product-requests, bs-sip-toh-activation | Cuentas, saldos, estados, transacciones, elegibilidad |
| `us-core-operation` | pd-sip-toh-eecc, pd-sip-toh-installments, pd-sip-toh-cash-credit, pd-sip-toh-cash-advance, pd-sip-toh-defer, pd-sip-toh-credit-line, bs-sip-toh-payments | Operaciones financieras, simulaciones, desembolsos |
| `us-core-user` | bs-sip-toh-card-cvv-data, bs-sip-toh-payments, bs-sip-toh-card-change-pin, bs-sip-toh-product-requests | OTP (generar/validar), cambio de PIN |
| `us-component-notification` | bs-sip-toh-payments, bs-sip-toh-activation, bs-sip-toh-product-requests, pd-sip-toh-cash-credit, pd-sip-toh-cash-advance | Envio de emails/SMS de confirmacion, delivery OTP |
| `us-component-cache` | pd-sip-toh-home, pd-sip-toh-campaigns, bs-sip-toh-card-config, bs-sip-toh-card-change-pin | Cache de datos de producto, catalogo |
| `us-core-worker` | pd-sip-toh-eecc | Procesamiento batch, generacion de documentos |

> **Nota:** `jn-sip-toh-dispatcher` no invoca core services — solo enruta a otros MS.
> **Nota:** `bs-sip-toh-product-requests` usa `us-core-user` para OTP generate/validate, `us-core-account` para elegibilidad/limites, y `us-component-notification` para delivery OTP. Luego delega la ejecucion al `pd-sip-toh-{sub-product}` correspondiente.

---

## 8. STACK TECNOLOGICO

| Componente | Tecnologia |
|-----------|-----------|
| **Runtime** | Java 25 LTS + Spring Boot 4.0.x (Spring Framework 7) + Jakarta EE 11 |
| **Runtime (dispatcher)** | Spring Boot 4.0 + **WebFlux** (solo `jn-sip-toh-dispatcher`) |
| **Runtime (demas MS)** | Spring Boot 4.0 + **Virtual Threads** (MVC + VT) |
| **Database** | MongoDB 7.x (Replica Set, 14 databases — 1 por MS, excepto dispatcher) |
| **Cache** | Redis Cluster 7.x (6 nodos) + Caffeine L1 (solo capa Producto) |
| **Messaging** | GCP Pub/Sub (domain events para outbox pattern) |
| **Resilience** | Resilience4j 2.x (CB + Bulkhead + Retry + TimeLimiter per-endpoint) |
| **Outbox** | MongoDB Change Streams en MS write-heavy (payments, pd-sip-toh-cash-credit, pd-sip-toh-cash-advance) |
| **Encryption** | RSA+AES (sip-encrypt-util) — bs-sip-toh-card-cvv-data, bs-sip-toh-card-change-pin |
| **Shared Libs** | `sip-encrypt-util`, `sip-exception-handler` |

> Para detalle de MongoDB schemas, Outbox pattern y propuestas de reactividad, ver **`mongodb-schemas.md`** e **`implementation-guide.md`**.

---

## 9. TIMEOUTS PER-ENDPOINT

```mermaid
graph TD
    subgraph "Tier 1: ≤3s — Cache-backed"
        T1A["GET /pd-sip-toh-home/v1/catalog"]
        T1B["GET /pd-sip-toh-home/v1/banks/{type}"]
        T1C["GET /bs-sip-toh-card-config/v1/permissions/check"]
    end

    subgraph "Tier 2: ≤5s — Direct reads"
        T2A["GET /pd-sip-toh-home/v1/transactions"]
        T2B["GET /pd-sip-toh-campaigns/v1/campaigns"]
        T2C["GET /bs-sip-toh-card-cvv-data/v1/customers"]
        T2D["GET /pd-sip-toh-installments/v1/eligible-transactions"]
        T2E["GET /bs-sip-toh-product-requests/v1/eligibility/{code}"]
    end

    subgraph "Tier 3: ≤10s — Transactional writes"
        T3A["POST /bs-sip-toh-payments/v1/debit-card"]
        T3B["POST /bs-sip-toh-payments/v1/ahorramas"]
        T3C["POST /pd-sip-toh-cash-credit/v1/requests"]
        T3D["POST /bs-sip-toh-card-change-pin/v1/changes"]
        T3E["POST /bs-sip-toh-product-requests/v1/requests/initiate"]
        T3F["POST /pd-sip-toh-installments/v1/plans"]
    end

    subgraph "Tier 4: ≤15s — Multi-step (OTP + delegacion)"
        T4A["GET /pd-sip-toh-eecc/v1/statements/{id}/pdf"]
        T4B["POST /pd-sip-toh-cash-advance/v1/requests"]
        T4C["POST /pd-sip-toh-credit-line/v1/requests"]
        T4D["POST /bs-sip-toh-product-requests/v1/requests/execute"]
    end

    style T1A fill:#d3f9d8,stroke:#2f9e44
    style T1B fill:#d3f9d8,stroke:#2f9e44
    style T1C fill:#d3f9d8,stroke:#2f9e44
    style T3A fill:#d0ebff,stroke:#1c7ed6
    style T3B fill:#d0ebff,stroke:#1c7ed6
    style T4A fill:#fff3bf,stroke:#f59f00
    style T4D fill:#fff3bf,stroke:#f59f00
```

---

## 10. TIMELINE

```mermaid
gantt
    title Migracion v3.4 (~38 semanas)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Phase 0 — Foundation (2 sem)
    Infra MongoDB + Redis Cluster             :f0, 2026-03-16, 14d
    Maven Archetype SB4 + shared libs         :f1, 2026-03-16, 14d

    section Phase 1 — Journey + Producto (8 sem)
    jn-sip-toh-dispatcher build (WebFlux)     :jn1, after f0, 14d
    pd-sip-toh-home build                     :p1, after f0, 14d
    pd-sip-toh-eecc build                     :p2, after f0, 21d
    pd-sip-toh-campaigns build                :p3, after f0, 14d
    pd-sip-toh-installments build             :p4, after f0, 21d
    Shadow + Cutover Journey+Producto         :c1, after p2, 14d

    section Phase 2 — Negocio (10 sem)
    bs-sip-toh-payments build                 :pay1, after c1, 21d
    bs-sip-toh-product-requests build         :preq1, after c1, 21d
    bs-sip-toh-activation build               :act1, after c1, 10d
    bs-sip-toh-card-change-pin build          :pin1, after c1, 7d
    bs-sip-toh-card-config build              :cfg1, after c1, 7d
    bs-sip-toh-card-cvv-data build            :cvv1, after c1, 14d
    Shadow + Cutover Negocio                  :c2, after pay1, 14d

    section Phase 3 — Sub-Productos + Integracion OTP (8 sem)
    pd-sip-toh-cash-credit build              :cc1, after c2, 14d
    pd-sip-toh-cash-advance build             :ca1, after c2, 14d
    pd-sip-toh-defer build                    :df1, after c2, 10d
    pd-sip-toh-credit-line build              :cl1, after c2, 7d
    Integracion OTP product-requests ↔ sub-pd :otp1, after cc1, 14d
    Shadow + Cutover Sub-Productos            :c3, after otp1, 14d

    section Phase 4 — Multi-Canal + Cleanup (2 sem)
    Validacion multi-canal (headers/routing)  :mc1, after c3, 7d
    Decommission legacy repos                 :cl, after mc1, 7d
```

---

## 11. ESTRATEGIA MULTI-CANAL

### 11.1 Headers Estandarizados

Todos los canales (mobile, web, desktop) usan el **mismo set de endpoints**. La diferenciacion se logra via headers estandarizados que se propagan en toda la cadena: App → Apigee → Dispatcher → MS → Core.

| Header | Required | Descripcion | Ejemplo |
|--------|----------|-------------|---------|
| `X-Platform` | Si | Plataforma cliente | `SIP`, `AGORA` |
| `X-App-Config` | Si | Configuracion de app | `SIP`, `AGORA` |
| `X-App-Version` | Si | Version semantica | `5.1.0` |
| `X-Device-Id` | Si | ID unico dispositivo | `DEV-abc-123` |
| `X-Device-UUID` | Condicional | UUID para tracking | `uuid-xxx` |
| `X-Device-Ip` | Si | IP del cliente | `10.0.0.1` |
| `X-Model` | Opcional | Modelo dispositivo | `iPhone 15` |
| `X-Channel` | Interno | Codigo canal (propagado) | `14` (Tunki) |

### 11.2 Estrategia de Routing por Canal

```mermaid
graph LR
    subgraph clients ["Canales"]
        MOB["📱 Mobile"]
        WEB["🌐 Web"]
        DESK["🖥️ Desktop"]
    end

    subgraph gateway ["API Gateway"]
        APIGEE["Apigee<br/><i>Inyecta X-Channel<br/>segun origen</i>"]
    end

    subgraph journey ["Dispatcher"]
        DISP["jn-sip-toh-dispatcher<br/><i>Lee X-Platform, X-App-Version<br/>Adapta timeouts/routing</i>"]
    end

    subgraph ms ["Microservicios"]
        MS1["pd-sip-toh-campaigns<br/><i>X-App-Version → version gating</i>"]
        MS2["bs-sip-toh-product-requests<br/><i>X-Platform → flujo OTP</i>"]
        MS3["pd-sip-toh-home<br/><i>X-Platform → feature set</i>"]
    end

    MOB & WEB & DESK -->|"Headers"| APIGEE
    APIGEE -->|"+X-Channel"| DISP
    DISP --> MS1 & MS2 & MS3

    style DISP fill:#fcc419,stroke:#f59f00,color:#000
```

### 11.3 Reglas de Propagacion

1. **Un solo set de endpoints** para todos los canales — no existe BFF por canal ni transformacion de response.
2. **Dispatcher adapta** timeouts y routing por canal via headers (ej: mobile puede tener timeout diferente a web).
3. **`X-App-Version`** habilita version gating, especialmente en `pd-sip-toh-campaigns` (mostrar campanas segun version de app).
4. **`X-Platform`** diferencia SIP vs AGORA (flujos OTP distintos, feature sets distintos).
5. **Propagacion completa:** Todos los headers se propagan en toda la cadena hasta los core services, permitiendo auditoria y tracing end-to-end.

---

## 12. RESUMEN EJECUTIVO

### 15 Microservicios — Naming Convention: `{tipo}-sip-toh-{micro}`

| # | MS | Tipo | Capa | EP | Feature | Core Services usados | Justificacion clave |
|---|-----|------|------|-----|---------|---------------------|-------------------|
| 1 | `jn-sip-toh-dispatcher` | jn | 🟡 | 2 | — | (routing only) | WebFlux dispatcher, non-blocking routing |
| 2 | `pd-sip-toh-home` | pd | 🟠 | 6 | #01 | customer, cache | Home del producto, mayor trafico, hub central |
| 3 | `pd-sip-toh-eecc` | pd | 🟠 | 8 | #07 | account, operation | Dominio regulado, docs pesados, picos por ciclo |
| 4 | `pd-sip-toh-campaigns` | pd | 🟠 | 5 | — | account, cache | Orquestador campanas, gateway a sub-productos (READ) |
| 5 | `pd-sip-toh-installments` | pd | 🟠 | 8 | #12 | account, operation | Consulta + reestructuracion de transacciones del producto |
| 6 | `pd-sip-toh-cash-credit` | pd | 🟠 | 6 | #14 | account, operation, notification | Sub-producto: cuenta externa, validacion bancaria |
| 7 | `pd-sip-toh-cash-advance` | pd | 🟠 | 3 | #15 | account, operation, notification | Sub-producto: misma cuenta, campanas/tasas propias |
| 8 | `pd-sip-toh-defer` | pd | 🟠 | 5 | #13 | account, operation | Sub-producto: aplazamiento, ≠ Pase a Cuotas |
| 9 | `pd-sip-toh-credit-line` | pd | 🟠 | 3 | #16 | account, operation | Sub-producto: cambio de limite, scoring |
| 10 | `bs-sip-toh-payments` | bs | 🔵 | 6 | #09,#10,#11 | account, operation, user, notification | Mas critico, multi-producto, idempotency+lock |
| 11 | `bs-sip-toh-product-requests` | bs | 🔵 | 5 | — | account, user, notification | **NUEVO**: OTP centralizado + orquestacion ejecucion (WRITE) |
| 12 | `bs-sip-toh-activation` | bs | 🔵 | 4 | #02 | customer, account, notification | Estado irreversible en core bancario |
| 13 | `bs-sip-toh-card-change-pin` | bs | 🔵 | 2 | #04 | user, cache | Data sensible, encryption, brute-force 3/24h |
| 14 | `bs-sip-toh-card-config` | bs | 🔵 | 3 | #03 | customer, cache | Toggles reversibles, modifica estado en core |
| 15 | `bs-sip-toh-card-cvv-data` | bs | 🔵 | 4 | #05,#06 | customer, account, user | PCI-DSS, RSA+AES, OTP obligatorio, sin cache |
| | **TOTAL** | | | **~70** | **16 features** | | |

### Principios aplicados

1. **Naming convention:** `{tipo}-sip-toh-{micro}` (jn/pd/bs) — 3 prefijos
2. **3 Capas:** Journey (routing) / Producto (read + sub-productos) / Negocio (write + seguridad)
3. **Campaigns + Product-Requests:** Separacion READ (campanas/navegacion) de WRITE (OTP/ejecucion)
4. **OTP centralizado:** `bs-sip-toh-product-requests` centraliza validacion OTP para todos los sub-productos
5. **Sin intermediarios para core:** Cada MS integra directo con los core services de su dominio
6. **Endpoint convention:** `/{tipo}-sip-toh-{micro}/v1/{resource}` — Fresh v1
7. **Multi-canal:** Headers estandarizados + dispatcher channel-aware (sin BFF por canal)
8. **WebFlux solo en dispatcher:** Todos los demas MS usan Virtual Threads + MVC

### Cambios respecto a v3.3

| Cambio | Detalle |
|--------|---------|
| **Prefijo `product` eliminado** | Sub-productos renombrados de `product-sip-toh-*` a `pd-sip-toh-*` (3 prefijos en vez de 4) |
| **Installments movido** | De `bs-sip-toh-installments` (Negocio) a `pd-sip-toh-installments` (Producto) |
| **+1 MS nuevo** | `bs-sip-toh-product-requests` — OTP centralizado para sub-productos |
| **OTP centralizado** | Los sub-productos ya no manejan OTP individualmente; `product-requests` centraliza |
| **Multi-canal formalizado** | Estrategia de headers estandarizados + dispatcher channel-aware |
| **Fresh v1** | Todos los endpoints arrancan en v1 (paths nuevos alineados con codigo existente) |
| **14 → 15 MS** | Total de microservicios actualizado |
| **~65 → ~70 endpoints** | +5 (product-requests) +2 (installments ajustados) |

---

> **Suite de Arquitectura Tunki TOH v3.4** — Ver [`as-is-repos/README.md`](as-is-repos/README.md) para el indice completo de documentacion.
