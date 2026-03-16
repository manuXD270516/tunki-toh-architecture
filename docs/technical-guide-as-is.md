# Guia Tecnica AS-IS: Ecosistema Tunki TOH (Tarjeta OH)

> **Fecha:** 2026-03-08
> **Proposito:** Documentacion tecnica detallada de los 18 microservicios existentes en el ecosistema Tunki TOH.
> Este documento sirve como base de conocimiento para la propuesta de migracion v3.4 (18 -> 15 MS).

---

## Tabla de Contenidos

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)
2. [Arquitectura General AS-IS](#2-arquitectura-general-as-is)
3. [Mapeo AS-IS a TO-BE (v3)](#3-mapeo-as-is-a-to-be-v3)
4. [Matriz de Tecnologias](#4-matriz-de-tecnologias)
5. [Catalogo de Microservicios](#5-catalogo-de-microservicios)
   - [5.1 Capa UX (BFF)](#51-capa-ux-bff)
   - [5.2 Capa Gateway](#52-capa-gateway)
   - [5.3 Capa Domain](#53-capa-domain)
   - [5.4 Servicio Externo](#54-servicio-externo)
6. [Mapa de Integraciones](#6-mapa-de-integraciones)
7. [Patrones Comunes](#7-patrones-comunes)
8. [Hallazgos Criticos para Migracion](#8-hallazgos-criticos-para-migracion)
9. [Antes y Despues Tecnico: AS-IS vs TO-BE (v3)](#9-antes-y-despues-tecnico-as-is-vs-to-be-v3)
   - [9.1 Vista General de la Transformacion](#91-vista-general-de-la-transformacion)
   - [9.2 Comparacion Tecnica Completa](#92-comparacion-tecnica-completa)
   - [9.3 Topologia de Servicios](#93-topologia-de-servicios-antes-vs-despues)
   - [9.4 Capa de Datos](#94-capa-de-datos-antes-vs-despues)
   - [9.5 Resiliencia](#95-resiliencia-antes-vs-despues)
   - [9.6 Stack Tecnologico](#96-stack-tecnologico-antes-vs-despues)
   - [9.7 Patron de Comunicacion](#97-patron-de-comunicacion-antes-vs-despues)
   - [9.8 Distribucion de Features](#98-distribucion-de-features-antes-vs-despues)
   - [9.9 Modelo de Autenticacion](#99-modelo-de-autenticacion-antes-vs-despues)
   - [9.10 Observabilidad](#910-observabilidad-antes-vs-despues)
   - [9.11 Impacto en Rendimiento](#911-impacto-en-rendimiento-estimacion)
   - [9.12 Resumen Ejecutivo de la Transformacion](#912-resumen-ejecutivo-de-la-transformacion)

---

## 1. Resumen Ejecutivo

El ecosistema Tunki TOH consta de **18 microservicios activos** (+ 1 repo vacio: `agora-migration-database`) distribuidos en 4 capas:

| Capa | Cantidad | Proposito |
|------|----------|-----------|
| **UX (BFF)** | 8 | Orquestacion, transformacion de datos, validaciones de negocio |
| **Gateway** | 6 | Proxy/adaptador hacia servicios core FOH y core internos |
| **Domain** | 3 | Logica de dominio, integracion directa con FOH API |
| **Externo** | 1 | Adaptador legacy hacia 9 servicios core internos |

**Total endpoints REST:** ~120+ (entre UX, Gateway y Domain)
**Total clases @Service:** 172 (implementaciones de logica de negocio)

---

## 2. Arquitectura General AS-IS

### 2.1 Diagrama de Capas Completo

```mermaid
graph TB
    APP["App Movil / Web"] --> APIGEE["Apigee API Gateway<br/>Rate Limit - Routing"]

    subgraph ux ["CAPA UX (BFF) — 8 Microservicios"]
        direction LR
        UX_CMD["us-ux-cmd-toh-apigee<br/><i>16 controllers<br/>Comandos TC</i>"]
        UX_QRY["us-ux-qry-toh-apigee<br/><i>15 controllers<br/>Consultas TC</i>"]
        UX_EECC["us-ux-qry-toh-eecc<br/><i>2 controllers<br/>Estado de Cuenta</i>"]
        UX_PAY["us-ux-payment-toh<br/><i>2 controllers<br/>Pagos</i>"]
        UX_OPS["us-ux-operations-toh<br/><i>1 controller<br/>PIN (Circuit Breaker)</i>"]
        UX_DET["us-ux-details-toh<br/><i>1 controller<br/>Datos Tarjeta + OTP</i>"]
        UX_AHO["us-ux-ahorroh<br/><i>1 controller<br/>Cuenta AhorroH</i>"]
        UX_TOH["us-ux-toh<br/><i>Legacy BFF<br/>MySQL + Redis</i>"]
    end

    subgraph gw ["CAPA GATEWAY — 6 Microservicios"]
        direction LR
        GW_AUTH["us-gateway-auth-foh<br/><i>OAuth2 Tokens</i>"]
        GW_CMD["us-gateway-cmd-toh<br/><i>13 controllers<br/>Proxy CMD -> FOH</i>"]
        GW_QRY["us-gateway-qry-toh<br/><i>14 controllers<br/>Proxy QRY -> FOH</i>"]
        GW_EECC["us-gateway-qry-toh-eecc<br/><i>EECC -> FOH</i>"]
        GW_PROD["us-gateway-qproducts<br/><i>Productos + Cache</i>"]
        GW_AHO["us-gateway-qry-ahorroh<br/><i>AhorroH -> FOH</i>"]
    end

    subgraph dm ["CAPA DOMAIN — 3 Microservicios"]
        direction LR
        DM_DET["us-domain-details-toh<br/><i>Datos Tarjeta<br/>RSA+AES + JWT</i>"]
        DM_OPS["us-domain-operations-toh<br/><i>Cambio PIN<br/>Encryption</i>"]
        DM_PAY["us-domain-payment-toh<br/><i>Pagos<br/>Multi-fuente</i>"]
    end

    subgraph ext ["SERVICIO EXTERNO — Legacy"]
        EXT_FOH["us-ext-foh<br/><i>Java 1.8 / SB 2.3<br/>Adaptador 9 Core Services</i>"]
    end

    subgraph foh ["FOH API (Financiera OH)"]
        FOH_API["apis-saas.financieraoh.local<br/>apis.tarjetaoh.com.pe"]
    end

    subgraph core ["9 Core Services Internos"]
        CS_CUST["us-core-customer"]
        CS_ACC["us-core-account"]
        CS_OPS["us-core-operation"]
        CS_USER["us-core-user"]
        CS_WORK["us-core-worker"]
        CS_COMM["us-core-commerce"]
        CS_NOTIF["us-component-notification"]
        CS_CACHE["us-component-cache"]
        CS_PROF["us-ux-customer-profile"]
    end

    APIGEE --> UX_CMD & UX_QRY & UX_EECC & UX_PAY & UX_OPS & UX_DET & UX_AHO & UX_TOH

    UX_CMD --> GW_CMD
    UX_QRY --> GW_QRY
    UX_EECC --> GW_EECC
    UX_PAY --> DM_PAY
    UX_OPS --> DM_OPS
    UX_DET --> DM_DET
    UX_AHO --> GW_AHO
    UX_TOH --> GW_PROD & GW_AHO & GW_AUTH

    GW_CMD --> FOH_API
    GW_QRY --> FOH_API
    GW_EECC --> FOH_API
    GW_AHO --> FOH_API
    GW_PROD --> FOH_API
    GW_AUTH --> FOH_API

    DM_DET --> FOH_API
    DM_OPS --> FOH_API
    DM_PAY --> FOH_API

    EXT_FOH --> CS_CUST & CS_ACC & CS_OPS & CS_USER & CS_WORK & CS_COMM & CS_NOTIF & CS_CACHE & CS_PROF

    %% Foundation auth flow (transversal)
    UX_CMD & UX_QRY & UX_DET & UX_PAY -.->|"Foundation lib<br/>auto-auth"| GW_AUTH
    GW_AUTH -.->|"Token cache<br/>Redis 250s"| CS_CUST

    style EXT_FOH fill:#ff6b6b,stroke:#e03131,color:#fff
    style UX_TOH fill:#ffa94d,stroke:#e8590c,color:#fff
    style GW_AUTH fill:#51cf66,stroke:#2b8a3e,color:#fff
    style FOH_API fill:#748ffc,stroke:#4263eb,color:#fff
```

### 2.2 Patron CQRS AS-IS

La arquitectura actual implementa CQRS (Command Query Responsibility Segregation) con separacion fisica de servicios:

```mermaid
graph LR
    subgraph "COMMAND (Escritura)"
        direction TB
        C1["us-ux-cmd-toh-apigee<br/>(UX)"] --> C2["us-gateway-cmd-toh<br/>(Gateway)"] --> C3["FOH API<br/>(Mutaciones)"]
    end

    subgraph "QUERY (Lectura)"
        direction TB
        Q1["us-ux-qry-toh-apigee<br/>(UX)"] --> Q2["us-gateway-qry-toh<br/>(Gateway)"] --> Q3["FOH API<br/>(Consultas)"]
    end

    subgraph "DOMAIN (Flujos especializados)"
        direction TB
        D1["us-ux-payment-toh<br/>us-ux-details-toh<br/>us-ux-operations-toh"] --> D2["us-domain-payment-toh<br/>us-domain-details-toh<br/>us-domain-operations-toh"] --> D3["FOH API<br/>(Operaciones)"]
    end

    style C1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style C2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style Q1 fill:#ff922b,stroke:#e8590c,color:#fff
    style Q2 fill:#ff922b,stroke:#e8590c,color:#fff
    style D1 fill:#b197fc,stroke:#7950f2,color:#fff
    style D2 fill:#b197fc,stroke:#7950f2,color:#fff
```

### 2.3 Flujo de Request Tipico (Command)

```mermaid
sequenceDiagram
    autonumber
    participant App as App Movil
    participant Apigee as Apigee
    participant UX as UX-cmd-toh
    participant Foundation as Foundation Lib
    participant GWAuth as GW-auth-foh
    participant Redis as Redis
    participant CoreCust as us-core-customer
    participant GWCmd as GW-cmd-toh
    participant FOH as FOH API

    App->>Apigee: POST /c-toh/v1/payment/ohpay
    Apigee->>UX: Forward (headers: X-Customer-ID, etc.)

    Note over UX,Foundation: SipCardExecutor Pattern
    UX->>Foundation: Execute with FOH session
    Foundation->>Redis: Get cached FOH token
    alt Token expired or missing
        Foundation->>GWAuth: POST /gateway/auth-foh
        GWAuth->>FOH: OAuth2 client_credentials
        FOH-->>GWAuth: access_token (Bearer)
        GWAuth-->>Foundation: Token
        Foundation->>Redis: Cache token (TTL 250s)
    end
    Foundation->>CoreCust: Resolve customer by ID
    CoreCust-->>Foundation: Customer data

    UX->>GWCmd: POST /gateway/v1/ctoh/payment/ohpay
    GWCmd->>FOH: POST payment (con token + customer)
    FOH-->>GWCmd: Payment result
    GWCmd-->>UX: Gateway response (SIMPLE format)
    UX-->>Apigee: UX response (UX format)
    Apigee-->>App: 200 OK
```

> **Problema identificado:** El flujo tipico involucra **4 hops** (App -> Apigee -> UX -> Gateway -> FOH), con autenticacion y resolucion de cliente en cada request. Los timeouts de 100s se acumulan en cascade.

---

## 3. Mapeo AS-IS a TO-BE (v3)

### 3.1 Clasificacion por Scope de Negocio

Cada microservicio actual se mapea a uno o mas de los 12 MS propuestos en v3, organizados en 3 scopes de negocio segun la clasificacion de Diego Humpire:

```mermaid
graph TB
    subgraph asis ["AS-IS: 18 Microservicios (4 capas)"]
        direction LR
        subgraph ux_as ["UX (8)"]
            A1["us-ux-toh"]
            A2["us-ux-cmd-toh"]
            A3["us-ux-qry-toh"]
            A4["us-ux-operations-toh"]
            A5["us-ux-payment-toh"]
            A6["us-ux-qry-toh-eecc"]
            A7["us-ux-details-toh"]
            A8["us-ux-ahorroh"]
        end
        subgraph gw_as ["Gateway (6)"]
            G1["gw-auth-foh"]
            G2["gw-cmd-toh"]
            G3["gw-qry-toh"]
            G4["gw-qry-toh-eecc"]
            G5["gw-qproducts"]
            G6["gw-qry-ahorroh"]
        end
        subgraph dm_as ["Domain (3)"]
            D1["dm-details-toh"]
            D2["dm-operations-toh"]
            D3["dm-payment-toh"]
        end
        subgraph ext_as ["Externo (1)"]
            E1["ext-foh"]
        end
    end

    subgraph tobe ["TO-BE: 12 Microservicios (3 scopes)"]
        direction LR
        subgraph prod ["Producto (4)"]
            P1["pd-sip-toh-home"]
            P2["pd-sip-toh-eecc"]
            P3["bs-sip-toh-card-config"]
            P4["bs-sip-toh-card-cvv-data"]
        end
        subgraph neg ["Negocio (4)"]
            B1["bs-sip-toh-payments"]
            B2["bs-sip-toh-installments"]
            B3["bs-sip-toh-activation"]
            B4["bs-sip-toh-card-change-pin"]
        end
        subgraph sub ["Sub-Producto (4)"]
            S1["product-sip-toh-cash-credit"]
            S2["product-sip-toh-cash-advance"]
            S3["product-sip-toh-defer"]
            S4["product-sip-toh-credit-line"]
        end
    end

    A1 -->|"productos, ahorroh"| P1
    A1 -->|"ahorroh"| P2
    A3 -->|"transactions, campaigns, banks"| P1
    A3 -->|"config"| P3
    A3 -->|"customer, qualification"| P4
    A3 -->|"installment-plans, quota"| B2
    A3 -->|"campaigns maxicash"| S2
    A3 -->|"simulation defer"| S3
    A2 -->|"payments"| B1
    A2 -->|"installment-plans"| B2
    A2 -->|"block/associate"| B3
    A2 -->|"config"| P3
    A2 -->|"otp, sign-in"| P4
    A2 -->|"cash-credit, bank-account"| S1
    A2 -->|"cash-advance"| S2
    A2 -->|"defer"| S3
    A2 -->|"credit-line"| S4
    A4 --> B4
    A5 --> B1
    A6 --> P2
    A7 --> P4
    A8 --> P2
    G1 -->|"ELIMINADO"| P1
    G2 --> B1
    G3 --> P1
    G4 --> P2
    G5 --> P1
    G6 --> P2
    D1 --> P4
    D2 --> B4
    D3 --> B1
    E1 -->|"ELIMINADO"| P1

    style P1 fill:#ff922b,stroke:#e8590c,color:#fff
    style P2 fill:#ff922b,stroke:#e8590c,color:#fff
    style P3 fill:#ff922b,stroke:#e8590c,color:#fff
    style P4 fill:#ff922b,stroke:#e8590c,color:#fff
    style B1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B3 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B4 fill:#339af0,stroke:#1c7ed6,color:#fff
    style S1 fill:#b197fc,stroke:#7950f2,color:#fff
    style S2 fill:#b197fc,stroke:#7950f2,color:#fff
    style S3 fill:#b197fc,stroke:#7950f2,color:#fff
    style S4 fill:#b197fc,stroke:#7950f2,color:#fff
    style E1 fill:#ff6b6b,stroke:#e03131,color:#fff
    style G1 fill:#ff6b6b,stroke:#e03131,color:#fff
```

### 3.2 Tabla de Mapeo Detallado

| MS AS-IS | Feature SIP que cubre | Scope v3 | MS TO-BE v3 | Endpoints que migran |
|----------|----------------------|----------|-------------|---------------------|
| **us-ux-toh** | Productos, AhorroH legacy | Producto | `pd-sip-toh-home`, `pd-sip-toh-eecc` | /toh/ahorroh/* -> ux-eecc |
| **us-ux-cmd-toh-apigee** | Pagos, cuotas, activacion, config, cash-credit, maxicash, defer, credit-line, OTP, login | Multi-scope | `bs-sip-toh-payments`, `bs-sip-toh-installments`, `bs-sip-toh-activation`, `bs-sip-toh-card-config`, `bs-sip-toh-card-cvv-data`, `product-sip-toh-cash-credit`, `product-sip-toh-cash-advance`, `product-sip-toh-defer`, `product-sip-toh-credit-line` | 22 endpoints distribuidos en 9 MS |
| **us-ux-qry-toh-apigee** | Transacciones, campanas, configuracion, cuotas, pagos, maxicash, defer, bancos | Multi-scope | `pd-sip-toh-home`, `bs-sip-toh-card-config`, `bs-sip-toh-installments`, `product-sip-toh-cash-advance`, `product-sip-toh-defer` | 20 endpoints distribuidos en 5 MS |
| **us-ux-operations-toh** | #04 Cambio PIN | Negocio | `bs-sip-toh-card-change-pin` | 1 endpoint |
| **us-ux-payment-toh** | #09-11 Pagos | Negocio | `bs-sip-toh-payments` | 7 endpoints |
| **us-ux-qry-toh-eecc-apigee** | #07 Estado de cuenta | Producto | `pd-sip-toh-eecc` | 6 endpoints |
| **us-ux-details-toh** | #05-06 Datos tarjeta | Producto | `bs-sip-toh-card-cvv-data` | 1 endpoint |
| **us-ux-ahorroh** | AhorroH v2 | Producto | `pd-sip-toh-eecc` | 3 endpoints (savings) |
| **us-gateway-auth-foh** | Autenticacion transversal | **ELIMINADO** | Auth embebido en Foundation lib de cada MS | N/A |
| **us-gateway-cmd-toh-apigee** | Proxy de comandos | **ELIMINADO** | Cada MS integra directo con core services | N/A |
| **us-gateway-qry-toh-apigee** | Proxy de consultas | **ELIMINADO** | Cada MS integra directo con core services | N/A |
| **us-gateway-qry-toh-eecc** | Proxy EECC | **ELIMINADO** | `pd-sip-toh-eecc` integra directo | N/A |
| **us-gateway-qproducts-toh** | Proxy productos | **ELIMINADO** | `pd-sip-toh-home` integra directo | N/A |
| **us-gateway-qry-ahorroh** | Proxy AhorroH | **ELIMINADO** | `pd-sip-toh-eecc` integra directo | N/A |
| **us-domain-details-toh** | Datos tarjeta domain | Producto | `bs-sip-toh-card-cvv-data` (absorbe domain) | 1 endpoint |
| **us-domain-operations-toh** | PIN domain | Negocio | `bs-sip-toh-card-change-pin` (absorbe domain) | 1 endpoint |
| **us-domain-payment-toh** | Pagos domain | Negocio | `bs-sip-toh-payments` (absorbe domain) | 7 endpoints |
| **us-ext-foh** | Adaptador 9 core services | **ELIMINADO** | Cada MS integra directo con core services | N/A |

### 3.3 Que se Elimina y Por Que

| Capa eliminada | Razon |
|----------------|-------|
| **6 Gateways** | En v3 cada MS integra directamente con los core services que necesita. No hay intermediarios. |
| **us-ext-foh** | Legacy Java 1.8. Cada MS v3 llama directamente a los 9 core services. |
| **us-gateway-auth-foh** | Auth se resuelve dentro del Foundation lib de cada MS. No es un servicio separado. |
| **3 Domain services** | Se absorben dentro del MS de scope correspondiente (ux-payments absorbe domain-payment, etc.). |

### 3.4 Impacto: De 4 Capas a Flat

```mermaid
graph LR
    subgraph asis ["AS-IS: 4 capas, 4 hops"]
        direction TB
        A["App"] --> B["Apigee"] --> C["UX BFF"] --> D["Gateway"] --> E["FOH/Core"]
    end

    subgraph tobe ["TO-BE: 1 capa, 2 hops"]
        direction TB
        F["App"] --> G["Apigee"] --> H["MS (ux-*)"] --> I["Core Services"]
    end

    asis -.->|"Migracion v3"| tobe

    style C fill:#339af0,stroke:#1c7ed6,color:#fff
    style D fill:#ff922b,stroke:#e8590c,color:#fff
    style H fill:#51cf66,stroke:#2b8a3e,color:#fff
```

> **Beneficio principal:** Reduccion de latencia de ~4 hops (UX->GW->Domain->FOH) a ~2 hops (MS->CoreService). Eliminacion de 10 servicios intermediarios.

---

## 4. Matriz de Tecnologias

| Repo | Spring Boot | Java | Virtual Threads | Redis | DB | Circuit Breaker | Pub/Sub | Foundation Lib |
|------|-------------|------|-----------------|-------|-----|-----------------|---------|----------------|
| us-ux-toh | 3.5.9 | 21 | No | Jedis + @Cacheable | MySQL/JPA/Flyway | No | No | Retrofit/OkHttp |
| us-ux-cmd-toh-apigee | 3.5.8 | 21 | Si | Via foundation | - | No | No | foundation-toh-httpclient |
| us-ux-qry-toh-apigee-private | 3.5.7 | 21 | No | Via foundation | - | No | No | foundation-toh-httpclient |
| us-ux-operations-toh | 3.5.6 | 21 | No | Via foundation | - | **Si (Resilience4j)** | No | sip + encryption |
| us-ux-payment-toh | 3.5.3 | 21 | No | Via foundation | - | No | No | foundation-toh-httpclient |
| us-ux-qry-toh-eecc-apigee | 3.5.7 | 21 | Si | Via foundation | - | No | No | lib-foundation-toh |
| us-ux-details-toh | 3.5.7 | 21 | Si | Via foundation | - | No | No | foundation-toh-httpclient |
| us-ux-ahorroh | 3.5.3 | 21 | No | Via foundation | - | No | No | sip + encryption |
| **us-ext-foh** | **2.3.12** | **1.8** | **No** | **Jedis** | **-** | **No** | **GCP Pub/Sub** | **Retrofit/OkHttp** |
| us-gateway-auth-foh | 3.5.9 | 21 | No | Jedis | - | No | No | Retrofit 3.0 |
| us-gateway-cmd-toh-apigee | 3.5.8 | 21 | Si | Via foundation | - | No | No | foundation-toh-httpclient |
| us-gateway-qproducts-toh | 3.4.2 | 21 | No | Spring Data Redis | - | No | No | sip + encryption |
| us-gateway-qry-ahorroh | 3.4.3 | 21 | No | - | - | No | No | sip + foh-response-validator |
| us-gateway-qry-toh-apigee | 3.5.7 | 21 | No | **Redisson** | - | No | GCP Pub/Sub | foundation-toh-httpclient |
| us-gateway-qry-toh-eecc | 3.5.7 | 21 | Si | Via foundation | - | No | No | lib-foundation-toh |
| us-domain-details-toh | 3.5.7 | 21 | Si | Via foundation | - | No | No | lib-foundation-toh |
| us-domain-operations-toh | 3.5.7 | 21 | Si | Via foundation | - | No | No | sip + foh-response-validator |
| us-domain-payment-toh | 3.5.0 | 21 | No | - | - | No | No | foh-response-validator |

> **Nota critica:** `us-ext-foh` es el UNICO servicio en Java 1.8 + Spring Boot 2.x. Todo el resto esta en Java 21 + Spring Boot 3.x.

---

## 5. Catalogo de Microservicios

---

### 5.1 Capa UX (BFF)

---

#### 5.1.1 us-ux-toh (Legacy BFF)

| Campo | Valor |
|-------|-------|
| **artifactId** | `uxtoh` |
| **groupId** | `pe.indigital.tunki.ux` |
| **Spring Boot** | 3.5.9 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/toh` |

**Proposito de Negocio:** BFF legacy original de la Tarjeta OH. Es la **puerta de entrada historica** al ecosistema. Maneja la vista de productos de ahorro (AhorroH), que es una cuenta de ahorro vinculada a la tarjeta de credito SIP. Es el UNICO servicio con base de datos relacional MySQL (gestion de sesiones, cache de productos, datos de usuario).

**Scope v3:** Se fragmenta en `pd-sip-toh-home` (catálogo, productos) y `pd-sip-toh-eecc` (AhorroH: balance, detalles, movimientos). MySQL se elimina, Redis y MongoDB lo reemplazan.

**Relacion con flujo de negocio:** Este servicio es el **punto de entrada legacy** cuando el usuario abre la seccion de Tarjeta OH en la app Tunki. Desde aqui se consultan los productos de ahorro y se navega hacia el resto del ecosistema.

**Endpoints:**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/toh/ahorroh/balance` | Consulta saldo ahorroh |
| POST | `/toh/ahorroh/details` | Detalle cuenta ahorroh |
| POST | `/toh/ahorroh/movements` | Movimientos ahorroh |
| POST | `/toh/ahorroh/products` | Productos ahorroh |
| GET | `/` | Home/health check |

**Dependencias clave:**
- `spring-boot-starter-data-jpa` + MySQL Driver + Flyway
- `spring-boot-starter-data-redis` (Jedis) + `spring-boot-starter-cache`
- `com.squareup.retrofit2:retrofit` + `okhttp3`
- `tunki-encrypt-util` v2.1.1
- `agora-common-entity` v1.0.22 (entidades compartidas)
- `spring-boot-starter-thymeleaf` (templates HTML)
- Swagger Codegen (genera modelos de gateway-foh y core-customer)

**Integraciones (desde application-dev.properties):**
- `us-gateway-foh-service:8080` (FOH gateway - timeouts: 100s)
- `us-gateway-auth-foh-service:8080` (autenticacion - timeouts: 100s)
- `us-gateway-qproducts-toh-service:8080` (productos - timeouts: 100s)
- `us-gateway-qry-ahorroh-service:8080` (ahorroh queries - timeouts: 100s)
- `us-core-customer-service:8080` (clientes - timeouts: 600s!)
- MySQL: `us_ux_toh` database (HikariCP pool: min 2, max 10)
- Redis: cache @Cacheable (TTL 600s), tunki cache (TTL 150s)

**Observaciones criticas:**
- Unico servicio con base de datos relacional (MySQL)
- Timeouts de 100s en todas las integraciones (excesivamente altos)
- Customer service con timeout de 600s (10 minutos!)
- Redis autoconfiguration deshabilitada (maneja Redis manualmente)
- Flyway deshabilitado (`spring.flyway.enabled=false`)
- Prometheus metrics habilitadas
- Deeplink prefix: `qa.agora.com://` (para deep links en app)

---

#### 5.1.2 us-ux-cmd-toh-apigee (Command BFF Principal)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-cmd-toh-apigee-private` |
| **groupId** | `pe.indigital.tunki.ux` |
| **Spring Boot** | 3.5.8 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | Habilitado |
| **Base Path** | `/c-toh/v1`, `/c-toh/v0` |

**Proposito de Negocio:** Es el **BFF central de comandos** (escritura/mutacion) de toda la Tarjeta de Credito SIP. Concentra TODAS las operaciones que modifican estado: pagos, cuotas, bloqueo/activacion de tarjeta, configuracion, credito efectivo, maxicash, diferimiento, aumento de linea, OTP y login. Es el servicio con mayor acoplamiento funcional del ecosistema — razón principal de la separación en v3.

**Scope v3:** Este servicio se **fragmenta en 9 MS** segun scope de negocio:
- Producto: `bs-sip-toh-card-config` (config), `bs-sip-toh-card-cvv-data` (OTP/login)
- Negocio: `bs-sip-toh-payments` (pagos), `bs-sip-toh-installments` (cuotas), `bs-sip-toh-activation` (bloqueo/asociacion)
- Sub-Producto: `product-sip-toh-cash-credit` (credito efectivo + bank-account), `product-sip-toh-cash-advance` (cash-advance), `product-sip-toh-defer` (diferimiento), `product-sip-toh-credit-line` (aumento linea)

**Relacion con flujo de negocio:** Todas las **acciones transaccionales** que el usuario realiza en la app (pagar, bloquear tarjeta, pedir credito, etc.) pasan por este servicio. Es write-heavy y requiere idempotencia, que actualmente NO tiene.

**Endpoints v1 (`/c-toh/v1`):**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| POST | `/payment/ohpay` | PaymentCreditCard | Pago via OhPay |
| POST | `/payment/ahorramas` | PaymentCreditCard | Pago via Ahorramas |
| POST | `/{statementId}/send-pdf` | SendingInformation | Enviar EECC PDF por email |
| POST | `/otp` | OTP | Generar/validar OTP |
| POST | `/sign-in` | Login | Login SIP |
| POST | `/installment-plans` | InstallmentPlan | Crear plan de cuotas |
| POST | `/installment-plans/simulate` | InstallmentPlan | Simular plan de cuotas |
| POST | `/defer/reschedule` | Defer | Reprogramar deuda |
| POST | `/credit-line/increase` | CreditLine | Aumentar linea de credito |
| POST | `/cash-credit` | CashCredit | Solicitar credito efectivo |
| POST | `/cash-credit/simulation` | CashCredit | Simular credito efectivo |
| POST | `/cash-advance` | CashAdvance | Disposicion de efectivo |
| POST | `/cash-advance/simulation` | CashAdvance | Simular disposicion |
| POST | `/block-card` | CardOperation | Bloquear tarjeta |
| POST | `/associate-card` | CardOperation | Asociar tarjeta |
| POST | `/config` | CardConfig | Configurar tarjeta |
| POST | `/bank-account/validate` | BankAccount | Validar cuenta bancaria |

**Endpoints v0 (`/c-toh/v0`) - Legacy/Raw:**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| POST | `/payment` | PaymentRaw | Pago raw (sin transformacion) |
| POST | `/otp` | OtpRaw | OTP raw |
| POST | `/block-card` | CardOperationRaw | Bloqueo raw |
| POST | `/associate-card` | CardOperationRaw | Asociacion raw |
| POST | `/config` | CardConfigRaw | Config raw |

**Integraciones:**
- `us-gateway-cmd-toh-apigee-private-service:8080` (gateway cmd)
- `us-gateway-qry-toh-apigee-private-service:8080` (gateway qry - para lecturas en comandos)
- `us-gateway-foh-service:8080` (gateway FOH legacy)
- `us-gateway-auth-foh-service:8080` (autenticacion)
- `us-ux-customer-profile-service:8080` (perfil de cliente)
- `us-component-cmd-otp-service:8080` (servicio OTP)
- `us-core-customer-service:8080` (clientes core)
- `us-core-user-service:8080` (usuarios core)

**Configuracion:**
- Foundation Redis TTL: 250s, HTTP Client TTL: 5s
- FR bypass habilitado (Facial Recognition 2.0 bypassed)
- Time restriction: 08:00 - 23:00
- OhPay code: 2, Ahorramas code: 1
- Cash credit validation: enabled
- Exception handler: response-type UX
- Postman mock: soportado para dev/qa/local

**Servicios @Service (22 clases):**
- SendingInformationServiceImpl, PaymentCreditCardServiceImpl, PaymentCreditCardV0ServiceImpl
- CardConfigServiceImpl, CardOperationServiceImpl, CreditLineServiceImpl
- CashAdvanceServiceImpl, CashCreditServiceImpl, BankAccountServiceImpl
- LoginServiceImpl, InstallmentPlanServiceImpl, OTPServiceImpl, DeferServiceImpl
- + 9 Repository implementations (AuthFoh, CardConfig, CardOperation, CashAdvance, CashCredit, CoreCustomer, CoreUser, CreditLine, CustomerProfile, etc.)

---

#### 5.1.3 us-ux-qry-toh-apigee-private (Query BFF Principal)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-qry-toh-apigee-private` |
| **groupId** | `pe.indigital.tunki.ux` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/q-toh/v1`, `/q-toh/v0`, `/q-toh/v2` |

**Proposito de Negocio:** Es el **BFF central de consultas** (lectura) de toda la Tarjeta de Credito SIP. Concentra TODAS las consultas: transacciones, campanas activas (banners de sub-productos), configuracion de tarjeta, cuotas, detalle de pagos, maxicash, diferimiento, calificacion de cliente, bancos. Es la contraparte read-only de us-ux-cmd-toh-apigee.

**Scope v3:** Este servicio se **fragmenta en 5 MS**:
- Producto: `pd-sip-toh-home` (transacciones, campanas, bancos, calificacion), `bs-sip-toh-card-config` (config)
- Negocio: `bs-sip-toh-installments` (cuotas, planes)
- Sub-Producto: `product-sip-toh-cash-advance` (montos disponibles, seguro), `product-sip-toh-defer` (simulacion)

**Relacion con flujo de negocio:** Este servicio alimenta la **vista principal (home)** de la tarjeta. Cuando el usuario abre su tarjeta SIP, se llaman los endpoints de transactions, campaigns y config. Los **banners de campañas** mostrados aqui son el trigger para que el usuario navegue a los 4 sub-productos (cash-credit, maxicash, defer, credit-line).

```mermaid
graph LR
    subgraph "us-ux-qry-toh-apigee: Hub de Lectura"
        T["transactions"] --> PROD["pd-sip-toh-home"]
        CAM["campaigns"] --> PROD
        BNK["banks"] --> PROD
        CFG["config"] --> CONF["bs-sip-toh-card-config"]
        INST["installment-plans"] --> CUOTAS["bs-sip-toh-installments"]
        MAXI["maxicash"] --> MX["product-sip-toh-cash-advance"]
        DEF["defer simulation"] --> DF["product-sip-toh-defer"]
    end

    style PROD fill:#ff922b,color:#fff
    style CONF fill:#ff922b,color:#fff
    style CUOTAS fill:#339af0,color:#fff
    style MX fill:#b197fc,color:#fff
    style DF fill:#b197fc,color:#fff
```

**Endpoints v1 (`/q-toh/v1`):**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| GET | `/transactions` | Transaction | Listar transacciones |
| GET | `/quota` | Quota | Consultar cuota |
| GET | `/payment-detail` | Payment | Detalle de pago |
| GET | `/customer` | Customer | Datos del cliente |
| GET | `/customer/validation` | Customer | Validacion de cliente |
| GET | `/installment-plans` | InstallmentPlan | Planes de cuotas |
| GET | `/config` | CheckCardConfig | Configuracion de tarjeta |
| GET | `/campaigns` | Campaign | Campanas activas |
| GET | `/campaign-amounts` | Campaign | Montos de campana |
| GET | `/available-amounts` | Maxicash | Montos disponibles maxicash |
| GET | `/insurance-information` | Maxicash | Info de seguro |
| GET | `/bank` | Bank | Datos bancarios |
| GET | `/review-card` | CardReview | Revision de tarjeta |
| GET | `/simulation` | Defer | Simulacion diferimiento |

**Endpoints v2 (`/q-toh/v2`):**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| GET | `/campaigns` | CampaignV2 | Campanas v2 (por version de app) |
| GET | `/campaigns/{code}/details` | CampaignV2 | Detalle de campana |

**Endpoints v0 (`/q-toh/v0`) - Legacy/Raw:**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| GET | `/config` | V0 | Config raw |
| GET | `/installment-plans` | V0 | Planes cuotas raw |
| GET | `/payment-detail` | V0 | Detalle pago raw |
| GET | `/transactions` | V0 | Transacciones raw |
| GET | `/review-card` | V0 | Revision tarjeta raw |

**Integraciones:**
- `us-gateway-qry-toh-apigee-private-service:8080` (gateway qry)
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`
- Redis TTL: 250s, HTTP Client TTL: 5s

**Configuracion UI (Firebase Storage):**
- Card images (SIP Cero, Credito SIP, Mastercard, Visa, Plus, etc.) - front & back SVGs
- Icon images por tipo de tarjeta (fisica/virtual)
- Campaign banners: linea de credito, credito efectivo, maxicash, diferimiento
- Campaign version gating: `since-version` por campana (e.g., 3.25.0+)
- Colores: rojo (#FF7A7A), verde (#1CCF78) para transacciones
- Time restriction: 08:00 - 19:35

**Servicios @Service (22+ clases):**
- TransactionServiceImpl, QuotaServiceImpl, PaymentServiceImpl, CustomerServiceImpl
- MaxicashServiceImpl, InstallmentPlanServiceImpl, CheckCardConfigServiceImpl
- DeferServiceImpl, CardReviewServiceImpl, BankServiceImpl
- CampaignServiceImpl, CampaignV2ServiceImpl, CampaignsByAppVersionService
- CampaignListV2Service, CampaignDetailV2Service, CampaignAmountsService
- V0ServiceImpl (legacy passthrough)
- + Repository implementations

---

#### 5.1.4 us-ux-operations-toh (Operaciones PIN)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-operations-toh` |
| **groupId** | `pe.indigital.tunki.ux` |
| **Spring Boot** | 3.5.6 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/operations-toh/v1/pin` |

**Proposito de Negocio:** Gestiona el **cambio de PIN de la tarjeta de credito** — una operacion de alta seguridad que requiere OTP, encriptacion RSA/AES y control de intentos (brute-force protection). Es el UNICO servicio con **circuit breaker (Resilience4j)**, lo que lo convierte en el ejemplo a seguir para resiliencia.

**Scope v3:** Migra directamente a `bs-sip-toh-card-change-pin` (Negocio). Absorbe su domain (us-domain-operations-toh). El circuit breaker se universaliza a todos los MS v3.

**Relacion con flujo de negocio:** Feature SIP #04. El usuario accede desde la configuración de su tarjeta. Flujo: Validar elegibilidad -> OTP -> Ingresar nuevo PIN (encriptado RSA+AES) -> Enviar al core. Max 3 intentos en 24h.

**Endpoints:**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/operations-toh/v1/pin/change` | Cambiar PIN de tarjeta |

**Dependencias unicas:**
- `spring-cloud-starter-circuitbreaker-resilience4j` (Spring Cloud 2025.0.0)
- `spring-boot-starter-data-rest`
- `sip` v3.3.0 + `encryption` v3.3.0
- `obfuscate` (ofuscacion de datos)

**Integraciones:**
- `us-domain-operations-toh-service:8080` (domain operations)
- `us-component-cmd-otp-service:8080` (validacion OTP)
- `us-gateway-qry-toh-apigee-private-service:8080` (consultas)
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`

**Encriptacion:**
- AES password: configurable
- RSA public/private keys: configurable (certificados X.509)
- RSA private key password: configurable

**Servicios @Service (6 clases):**
- PinServiceImpl (logica principal)
- PinValidator (validaciones de PIN)
- DailyAttemptService (control de intentos diarios)
- PinRepositoryImpl, OtpRepositoryImpl, CustomerRepositoryImpl

---

#### 5.1.5 us-ux-payment-toh (Pagos BFF)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-payment-toh` |
| **groupId** | `pe.indigital.tunki.payment` |
| **Spring Boot** | 3.5.3 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/payment/toh/v2` |

**Proposito de Negocio:** BFF para el **flujo de pagos de la tarjeta de credito** — el flujo mas critico del sistema financiero. Soporta 3 fuentes de pago: Tarjeta Debito SIP (OhPay), AhorraMas y Debito de otra entidad. Incluye validacion multi-paso (next-step pattern) antes de ejecutar el pago.

**Scope v3:** Migra a `bs-sip-toh-payments` (Negocio). Absorbe su domain (us-domain-payment-toh) que integra con us-bs-ahorramas, us-bs-ohpay y us-core-account.

**Relacion con flujo de negocio:** Features SIP #09, #10, #11. El usuario llega desde la vista de producto (ux-product) haciendo tap en "Pagar Tarjeta". Flujo: Ver detalle de deuda -> Seleccionar fuente de fondos -> Validar -> Ejecutar pago. Es **write-heavy y transaccional** — en v3 requiere idempotency key y distributed lock.

```mermaid
sequenceDiagram
    autonumber
    participant App as App
    participant UXPay as us-ux-payment-toh
    participant DmPay as us-domain-payment-toh
    participant FOH as FOH API / Core Services

    App->>UXPay: GET /payment/toh/v2/details
    UXPay->>DmPay: GET /domain/payment/toh/v2/details
    DmPay->>FOH: Consultar deuda
    FOH-->>DmPay: Deuda actual
    DmPay-->>UXPay: Detalle formateado
    UXPay-->>App: Vista de pago

    App->>UXPay: POST /payment/toh/v2/validation/next-step
    UXPay->>DmPay: POST /domain/payment/toh/v2/validation/next-step
    DmPay->>FOH: Validar pago
    DmPay-->>UXPay: Validacion OK
    UXPay-->>App: Continuar

    App->>UXPay: POST /payment/toh/v2/ohpay
    UXPay->>DmPay: POST /domain/payment/toh/v2/ohpay
    DmPay->>FOH: Ejecutar pago
    DmPay-->>UXPay: Pago exitoso
    UXPay-->>App: Constancia de pago
```

**Endpoints:**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| GET | `/payment/toh/v2/details` | Payment | Detalle de pago |
| POST | `/payment/toh/v2/ohpay` | Payment | Pagar con OhPay |
| POST | `/payment/toh/v2/ahorramas` | Payment | Pagar en Ahorramas |
| GET | `/payment/toh/v2/accounts` | Payment | Listar cuentas |
| POST | `/payment/toh/v2/debit/billing` | Payment | Debito automatico |
| GET | `/payment/toh/v2/debit/confirmation/{orderNumber}` | Payment | Confirmar debito |
| POST | `/payment/toh/v2/validation/next-step` | PaymentValidation | Siguiente paso validacion |

**Integraciones (desde application-dev.properties):**
- `us-domain-payment-toh-service:8080` (domain payment)
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`
- Redis TTL: 250s, HTTP Client TTL: 5s

**Servicios @Service (3 clases):**
- PaymentServiceImpl, PaymentValidationServiceImpl, BuildRequest

---

#### 5.1.6 us-ux-qry-toh-eecc-apigee (Estado de Cuenta BFF)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-qry-toh-eecc-apigee` |
| **groupId** | `pe.indigital.tunki.ux` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | Habilitado |
| **Base Path** | `/q-cards-toh/v1/card-statements`, `/q-cards-toh/v0` |

**Proposito de Negocio:** BFF para la **consulta de estados de cuenta (EECC)** de la tarjeta de credito — un dominio financiero regulado con requerimientos de auditoria. Muestra ciclos de facturacion, detalle consolidado por grupo (compras, cuotas, comisiones, seguros, devoluciones), y generacion de PDF del EECC.

**Scope v3:** Migra a `pd-sip-toh-eecc` (Producto). Absorbe gateway (us-gateway-qry-toh-eecc) e integra directo con core services.

**Relacion con flujo de negocio:** Feature SIP #07. El usuario navega desde la vista de producto (ux-product) haciendo tap en "Estado de Cuenta". Tiene picos al **cierre de ciclo de facturacion** (cada mes). Es read-heavy con datos pesados (vs transacciones que son livianas), razon por la cual se separa de ux-product en v3.

**Endpoints v1 (`/q-cards-toh/v1/card-statements`):**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| GET | `/details` | Detalle de estado de cuenta |
| GET | `/billing-cycles` | Ciclos de facturacion |
| GET | `/{statementId}/consolidated-details` | Detalle consolidado |
| GET | `/{statementId}/group-details` | Detalle por grupo |
| GET | `/{statementId}/pdf-link` | Link PDF del EECC |

**Endpoints v0 (`/q-cards-toh/v0/card-statements`):**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| GET | `/details` | Detalle raw |

**Integraciones:**
- `us-gateway-qry-toh-eecc-apigee-service:8080` (gateway EECC)
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`

**Configuracion UI:** Mismos colores e iconos que us-ux-qry-toh-apigee-private

**Servicios @Service (3 clases):**
- CardStatementServiceImpl, CardStatementRawServiceImpl, HeadersUtil

---

#### 5.1.7 us-ux-details-toh (Datos de Tarjeta BFF)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-details-toh` |
| **groupId** | `pe.indigital.tunki` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | Habilitado |
| **Base Path** | `/detail/toh/v1/card` |

**Proposito de Negocio:** BFF para la **consulta de datos PCI-DSS sensibles** de la tarjeta (numero completo, CVV, fecha de expiracion). Es un flujo de alta seguridad que requiere **OTP obligatorio** antes de revelar cualquier dato. Los datos NUNCA se cachean en ningun nivel.

**Scope v3:** Migra a `bs-sip-toh-card-cvv-data` (Producto). Absorbe domain (us-domain-details-toh). Aislado por seguridad PCI-DSS.

**Relacion con flujo de negocio:** Features SIP #05 y #06 (datos tarjeta titular y adicionales). El usuario tap "Ver datos de mi tarjeta" -> Validacion de elegibilidad -> OTP por SMS -> Datos encriptados RSA+AES -> App los descifra y muestra temporalmente.

**Endpoints:**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/detail/toh/v1/card/data` | Consultar datos de tarjeta (requiere OTP) |

**Integraciones:**
- `us-domain-details-toh-service:8080` (domain details)
- `us-component-cmd-otp-service:8080` (validacion OTP con featureCode: `TOH_SHOW_CARD_DATA_FLOW`)
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`
- Redis TTL: 250s, HTTP Client TTL: 5s

**Configuracion:**
- Message sanitization habilitada: "Algo inesperado ocurrio. Estamos trabajando para solucionarlo."
- Postman mock server soportado (dev/qa/local)
- Exception handler: response-type UX, sanitization enabled

**Servicios @Service (4 clases):**
- CardServiceImpl, BuildRequest, OtpRepositoryImpl, DomainDetailsRepositoryImpl

---

#### 5.1.8 us-ux-ahorroh (Ahorroh BFF v2)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-ahorroh` |
| **groupId** | `pe.indigital.tunki.ahorroh` |
| **Spring Boot** | 3.5.3 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/ahorroh/v2` |

**Proposito de Negocio:** BFF version 2 para la **cuenta de ahorro AhorroH** vinculada a la tarjeta de credito SIP. Permite consultar saldo, detalle de cuenta y movimientos de ahorro. Reemplaza la funcionalidad de ahorroh que vivia en us-ux-toh (legacy).

**Scope v3:** Migra a `pd-sip-toh-eecc` (Producto). AhorroH es parte del estado financiero de la cuenta y se agrupa con el estado de cuenta.

**Relacion con flujo de negocio:** AhorroH es una cuenta de ahorro que los clientes de Tarjeta OH pueden usar como fuente de fondos. Se accede desde la vista de producto o desde el EECC.

**Endpoints:**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/ahorroh/v2/balance` | Consulta saldo |
| POST | `/ahorroh/v2/details` | Detalle de cuenta |
| POST | `/ahorroh/v2/movements` | Movimientos |

**Dependencias unicas:**
- `sip` v3.3.0 (foundation SIP)
- `encryption` v3.3.0
- `exception-handler` v3.17.0
- `foh-response-validator` v3.17.0

**Integraciones:**
- `us-gateway-qry-ahorroh-service:8080`
- `us-core-customer-service:8080`
- Foundation: `us-gateway-auth-foh-service:8080`
- Redis TTL: 250s, HTTP Client TTL: 10s

**Servicios @Service (2 clases):**
- AhorrohServiceImpl, CustomerServiceImpl

---

### 5.2 Capa Gateway

---

#### 5.2.1 us-gateway-auth-foh (Autenticacion FOH)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-auth-foh` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Spring Boot** | 3.5.9 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Paths** | `/gateway/auth-foh`, `/gateway/public-auth-foh`, `/gateway/v0/auth-foh` |

**Proposito de Negocio:** Gateway central de **autenticacion OAuth2 con Financiera OH (FOH)**. Es el servicio transversal que obtiene y cachea tokens de acceso para que todos los demas MS puedan comunicarse con la API de FOH. Sin este servicio, ningun otro MS puede operar.

**Scope v3:** **ELIMINADO como servicio independiente**. En v3, la logica de autenticacion se embebe dentro del Foundation lib de cada MS, eliminando este hop extra.

**Relacion con flujo de negocio:** Es **transversal a TODOS los flujos**. Cada operacion (pago, consulta, cambio PIN, etc.) requiere un token FOH valido. El Foundation lib de cada MS llama a este gateway automaticamente cuando el token en Redis expira (TTL 250s).

**Endpoints:**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| POST | `/gateway/auth-foh` | AuthFoh | Autenticacion privada (client credentials) |
| POST | `/gateway/auth-foh/user-id` | AuthFoh | Auth con user ID |
| POST | `/gateway/public-auth-foh` | AuthPublicFoh | Autenticacion publica |
| POST | `/gateway/v0/auth-foh/otp` | Otp | Validacion OTP via auth |

**Integraciones (desde application-dev.properties):**
- `FOH API` directo: `${FOH_URL}` (Financiera OH API)
- Redis: host/port para cache de tokens
- RSA/AES: encriptacion de credenciales

**Configuracion critica:**
- FOH client-id/secret: OAuth2 credentials
- FOH public client-id/secret: para flujos publicos
- FOH grant-type: tipo de OAuth grant
- Timeouts: connect/read/write = 100s cada uno
- Channel code: 14

**Servicios @Service (1 clase):**
- AuthFohServiceImpl

---

#### 5.2.2 us-gateway-cmd-toh-apigee-private (Command Gateway Principal)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-cmd-toh-apigee-private` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Spring Boot** | 3.5.8 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | Habilitado |
| **Base Paths** | `/gateway/v1/ctoh`, `/gateway/c-toh/v0` |

**Proposito de Negocio:** Gateway de **comandos (escritura)** mas grande del ecosistema. Traduce las peticiones del UX-cmd hacia la API de Financiera OH (FOH). Cada endpoint recibe un request estructurado del UX, lo transforma al formato esperado por FOH, ejecuta la operacion y devuelve la respuesta. Cubre: pagos (OhPay, Ahorramas), cuotas, credito efectivo, maxicash, diferimiento, linea de credito, bloqueo, envio PDF, validacion cuenta bancaria.

**Scope v3:** **ELIMINADO**. En v3, cada MS integra directamente con los core services que necesita. La logica de este gateway se distribuye en: `bs-sip-toh-payments`, `bs-sip-toh-installments`, `bs-sip-toh-activation`, `product-sip-toh-cash-credit`, `product-sip-toh-cash-advance`, `product-sip-toh-defer`, `product-sip-toh-credit-line`.

**Relacion con flujo de negocio:** Es el **puente de escritura** entre la capa UX y FOH para TODOS los flujos transaccionales de la tarjeta de credito. Cada feature SIP (#02-#16) que implica mutacion pasa por aqui.

**Endpoints v1 (`/gateway/v1/ctoh`):**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/payment/ohpay` | Pago OhPay -> FOH |
| POST | `/payment/ahorramas` | Pago Ahorramas -> FOH |
| POST | `/{statementId}/send-pdf` | Envio PDF -> FOH |
| POST | `/installment-plans` | Plan cuotas -> FOH |
| POST | `/installment-plans/simulate` | Simulacion cuotas -> FOH |
| POST | `/defer/reschedule` | Diferimiento -> FOH |
| POST | `/credit-line/increase` | Linea credito -> FOH |
| POST | `/cash-credit` | Credito efectivo -> FOH |
| POST | `/cash-credit/simulation` | Simulacion credito -> FOH |
| POST | `/cash-advance` | Disposicion efectivo -> FOH |
| POST | `/cash-advance/simulation` | Simulacion disposicion -> FOH |
| POST | `/block-card` | Bloqueo tarjeta -> FOH |
| POST | `/associate-card` | Asociacion tarjeta -> FOH |
| POST | `/config` | Config tarjeta -> FOH |
| POST | `/bank-account/validate` | Validar cuenta -> FOH |

**Integraciones directas:**
- **FOH API:** `https://apis-saas-qas.financieraoh.local/` (client-id, channel-code: 14)
- **iZipay:** integracion para pagos (user configurable)
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`
- **GCP Pub/Sub:** suscripciones de notificacion de pago debito
  - `toh-debit-payment-notification-subscription`
  - `toh-debit-payment-notification-completed-publish`
  - Dead letter queue: `event-messaging-dead-letter-queue-publish`

**Configuracion:**
- HTTP Client TTL: **15s** (mas alto que UX layer)
- JWT private key: para firma de tokens
- Cash credit max financial protection: 4000
- Exception handler: response-type **SIMPLE** (no UX)

**Servicios @Service (18 clases):**
- SendingInformationServiceImpl, PaymentServiceImpl, InstallmentPlanServiceImpl
- DeferServiceImpl, CreditLineServiceImpl, CashCreditServiceImpl
- CashAdvanceServiceImpl, CardServiceImpl, BankAccountServiceImpl
- + 9 Repository implementations (V0, SendingInformation, Payment, InstallmentPlan, Defer, CreditLine, CashCredit, CashAdvance, Card, BankAccount)

---

#### 5.2.3 us-gateway-qry-toh-apigee-private (Query Gateway Principal)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-qry-toh-apigee-private` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/gateway/q-toh/v1/*` |

**Proposito de Negocio:** Gateway de **consultas (lectura)** mas grande. Traduce las peticiones del UX-qry hacia la API de FOH. Cubre: transacciones, cuotas, detalle de pagos, campanas, maxicash, diferimiento, calificacion, config, bancos. Es el **unico gateway con Redisson** (en vez de Jedis) y GCP Pub/Sub.

**Scope v3:** **ELIMINADO**. La logica se distribuye en: `pd-sip-toh-home` (transactions, campaigns, banks, qualification), `bs-sip-toh-card-config` (config), `bs-sip-toh-installments` (quota, installment-plans), `product-sip-toh-cash-advance` (available-amounts), `product-sip-toh-defer` (simulation).

**Relacion con flujo de negocio:** Es el **puente de lectura** entre la capa UX y FOH. Alimenta la vista principal de producto, las campanas (banners) que disparan sub-productos, y las consultas previas a operaciones transaccionales.

**Endpoints (`/gateway/q-toh/v1`):**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| GET | `/transactions` | Transacciones -> FOH |
| GET | `/quota` | Cuota -> FOH |
| GET | `/payment-detail` | Detalle pago -> FOH |
| GET | `/customer` | Cliente -> FOH |
| GET | `/customer/validation` | Validacion cliente -> FOH |
| GET | `/installment-plans` | Planes cuotas -> FOH |
| GET | `/config` | Config tarjeta -> FOH |
| GET | `/campaigns` | Campanas -> FOH |
| GET | `/available-amounts` | Montos maxicash -> FOH |
| GET | `/insurance-information` | Info seguro -> FOH |
| GET | `/bank` | Datos bancarios -> FOH |
| GET | `/review-card` | Revision tarjeta -> FOH |
| GET | `/simulation` | Simulacion diferimiento -> FOH |
| GET | `/qualification` | Calificacion -> FOH |

**Integraciones directas:**
- **FOH API:** `https://apis-saas-qas.financieraoh.local/`
  - connect-timeout: 100s, read-timeout: 100s, write-timeout: 100s
  - client-id, channel-code: 14
  - Preca: channel-code 6 (diferente canal)
- **Redisson** (no Jedis) para Redis
- **GCP Pub/Sub**: tunki-pubsub

**Configuracion:**
- HTTP Client TTL: **15s**
- Exception handler: response-type **SIMPLE**
- Ahorramas code: 1

**Servicios @Service (23 clases):**
- TransactionServiceImpl, QuotaServiceImpl, QualificationServiceImpl
- PaymentDetailServiceImpl, MaxicashServiceImpl, InstallmentPlanServiceImpl
- DeferSimulationImpl, CustomerServiceImpl, CheckCardConfigServiceImpl
- CashCreditServiceImpl, CardDetailServiceImpl, CampaignServiceImpl, BankServiceImpl
- + 10 Repository implementations

---

#### 5.2.4 us-gateway-qproducts-toh (Productos Gateway)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-qproducts-toh` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Spring Boot** | 3.4.2 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/gateway/qproducts/v1` |

**Proposito de Negocio:** Gateway para **consulta de productos de tarjeta** con cache Redis (TTL 60 min). Resuelve el catalogo de productos SIP disponibles para el cliente (tipos de tarjeta, planes, ofertas).

**Scope v3:** **ELIMINADO**. La logica de productos se absorbe en `pd-sip-toh-home` con cache multi-nivel (Caffeine L1 + Redis L2).

**Relacion con flujo de negocio:** Feature SIP #01. Alimenta la vista de producto principal con el catalogo de tarjetas del cliente.

**Endpoints:**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/gateway/qproducts/v1` | Consultar productos |
| DELETE | `/gateway/qproducts/v1/cache` | Invalidar cache |

**Integraciones:**
- FOH API (via config dev)
- Spring Data Redis (cache de productos, TTL: 60 min)
- `tunki-encrypt-util`, `sip` v3.3.0, `encryption` v3.3.0

**Configuracion:**
- Cache products TTL: 60 minutos
- HTTP Client TTL: 5s

**Servicios @Service (3 clases):**
- ProductFohServiceImpl, EncryptProductFohServiceImpl, BuildRequest

---

#### 5.2.5 us-gateway-qry-ahorroh (Ahorroh Gateway)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-qry-ahorroh` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Spring Boot** | 3.4.3 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Paths** | `/gateway/ahorroh/*` |

**Proposito de Negocio:** Gateway para **consultas de la cuenta de ahorro AhorroH**. Traduce requests de us-ux-ahorroh hacia FOH API para obtener saldo, detalles y movimientos de la cuenta de ahorro.

**Scope v3:** **ELIMINADO**. `pd-sip-toh-eecc` integra directamente con us-core-account para datos de ahorro.

**Relacion con flujo de negocio:** Soporta la funcionalidad de AhorroH (cuenta de ahorro vinculada a TC SIP). Es read-only.

**Endpoints:**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| GET | `/gateway/ahorroh/balance` | Saldo ahorroh -> FOH |
| GET | `/gateway/ahorroh/details` | Detalle ahorroh -> FOH |
| GET | `/gateway/ahorroh/movements` | Movimientos ahorroh -> FOH |

**Dependencias unicas:**
- `com.squareup.retrofit2:retrofit` v2.5.0 + Gson
- `sip` v3.3.0, `encryption` v3.3.0, `foh-response-validator` v3.17.0

**Integraciones (desde application-dev.properties):**
- FOH API: `https://apis-saas-qas.financieraoh.local`
- Encriptacion ahorroh: RSA/AES especifica para ahorroh

**Configuracion:**
- HTTP Client TTL: **10s**
- FOH timeouts: connect/read/write = 100s

**Servicios @Service (2 clases):**
- AhorrohServiceImpl, FohHeadersUtil

---

#### 5.2.6 us-gateway-qry-toh-eecc-apigee (EECC Gateway)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-qry-toh-eecc-apigee` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | Habilitado |
| **Base Paths** | `/gateway/q-cards-toh/v1/card-statements`, `/gateway/q-cards-toh/v0` |

**Proposito de Negocio:** Gateway para **estados de cuenta (EECC)**. Traduce requests de us-ux-qry-toh-eecc hacia FOH API. Tiene el **mayor numero de endpoints GET en un solo gateway** (11), cubriendo detalles, ciclos de facturacion, compras por tipo, comisiones, seguros, devoluciones y link PDF.

**Scope v3:** **ELIMINADO**. `pd-sip-toh-eecc` integra directamente con us-core-account y us-core-operation.

**Relacion con flujo de negocio:** Feature SIP #07. Toda la informacion financiera detallada del EECC pasa por este gateway. Tiene picos en cierre de ciclo de facturacion.

**Endpoints v1 (`/gateway/q-cards-toh/v1/card-statements`):**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| GET | `/details` | Detalle EECC -> FOH |
| GET | `/billing-cycles` | Ciclos facturacion -> FOH |
| GET | `/group-details` | Detalle por grupo -> FOH |
| GET | `/pending-purchases` | Compras pendientes -> FOH |
| GET | `/fees-penalties` | Comisiones/penalidades -> FOH |
| GET | `/multiple-installment-purchases` | Compras multiples cuotas -> FOH |
| GET | `/non-installment-purchases` | Compras sin cuotas -> FOH |
| GET | `/cash-loan-installments` | Cuotas prestamo efectivo -> FOH |
| GET | `/refunds-adjustments` | Devoluciones/ajustes -> FOH |
| GET | `/insurance` | Seguros -> FOH |
| GET | `/pdf-link` | Link PDF -> FOH |

**Integraciones directas:**
- **FOH API:** `https://apis.tarjetaoh.com.pe/qas/` (api-key, channel-code: 14)
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`

**Servicios @Service (2 clases):**
- FohRawRestAdapter, FohHeadersUtil

---

### 5.3 Capa Domain

---

#### 5.3.1 us-domain-details-toh (Detalles de Tarjeta Domain)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-domain-details-toh` |
| **groupId** | `pe.indigital.tunki` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | Habilitado |
| **Base Path** | `/domain/detail/toh/v1/card` |

**Proposito de Negocio:** Servicio de dominio para **datos PCI-DSS sensibles** de tarjeta (numero, CVV, fecha exp.). Es el unico servicio que maneja la **desencriptacion de datos del core y re-encriptacion para el cliente** usando RSA+AES y firma JWT. Datos NUNCA cacheados.

**Scope v3:** **Se absorbe** dentro de `bs-sip-toh-card-cvv-data` (Producto). La logica de encriptacion/JWT se mantiene pero dentro de un solo MS.

**Relacion con flujo de negocio:** Features SIP #05 y #06. Recibe el request de us-ux-details-toh (post OTP validation), obtiene los datos encriptados de FOH, los desencripta, los re-encripta con la clave publica del cliente, y firma un JWT. Card details TTL: 300s (5 min).

**Endpoints:**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/domain/detail/toh/v1/card/data` | Obtener datos tarjeta (encriptados) |

**Integraciones directas:**
- **FOH API:** `https://apis.tarjetaoh.com.pe/qas/` (api-key, channel-code: 14)
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`

**Configuracion critica:**
- Encriptacion: AES + RSA (public/private keys X.509)
- JWT: private key para firma, sanitize configurable
- Card details TTL: 300s (5 minutos cache)
- `lib-foundation-toh` v1.2.5, `tunki-encrypt-util`, `jjwt` v0.12.1

**Servicios @Service (3 clases):**
- CardDataServiceImpl, CardRepositoryImpl, FohHeadersUtil

---

#### 5.3.2 us-domain-operations-toh (Operaciones PIN Domain)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-domain-operations-toh` |
| **groupId** | `pe.indigital.tunki.domian` (nota: typo en package) |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | Habilitado |
| **Base Path** | `/domain/operation/toh/v1/pin` |

**Proposito de Negocio:** Servicio de dominio para **cambio de PIN** de la tarjeta. Recibe el PIN encriptado del UX, lo transforma al formato esperado por FOH/core, y ejecuta la operacion. Maneja la encriptacion/desencriptacion entre capas.

**Scope v3:** **Se absorbe** dentro de `bs-sip-toh-card-change-pin` (Negocio). La logica de encriptacion y el flujo de PIN se unifican en un solo MS.

**Relacion con flujo de negocio:** Feature SIP #04. Es la capa domain del cambio de PIN — recibe del UX post-OTP, transforma y envia al core.

> **Nota:** Tiene un typo en el package name: `pe.indigital.tunki.domian` (deberia ser `domain`).

**Endpoints:**
| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/domain/operation/toh/v1/pin/change` | Cambiar PIN -> FOH |

**Integraciones directas:**
- FOH API: `https://apis-saas-qas.financieraoh.local`
- GCP Pub/Sub: subscriptions para debit payment notifications
- Foundation: `us-core-customer-service:8080`, `us-gateway-auth-foh-service:8080`

**Dependencias:**
- `sip` v3.3.0, `encryption` v3.3.0
- `foh-response-validator` v3.17.0
- `obfuscate` (ofuscacion de datos sensibles)

**Configuracion:**
- JWT private key + sanitize
- RSA/AES encryption keys

**Servicios @Service (3 clases):**
- PinServiceImpl, PinRepositoryImpl, BuildRequest

---

#### 5.3.3 us-domain-payment-toh (Pagos Domain)

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-domain-payment-toh` |
| **groupId** | `pe.indigital.tunki.domain.payment` |
| **Spring Boot** | 3.5.0 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/domain/payment/toh/v2` |

**Proposito de Negocio:** Servicio de dominio para **pagos de tarjeta de credito** — el flujo financiero mas critico. Es el UNICO servicio que integra directamente con **servicios business externos** (us-bs-ahorramas, us-bs-ohpay) ademas de core services (us-core-account) y el procesador de entidad. Maneja las 3 fuentes de pago y la validacion multi-paso.

**Scope v3:** **Se absorbe** dentro de `bs-sip-toh-payments` (Negocio). Las integraciones con us-bs-ahorramas, us-bs-ohpay y us-core-account se mantienen pero desde un solo MS.

**Relacion con flujo de negocio:** Features SIP #09, #10, #11. Es la capa domain de pagos — orquesta: FOH API (detalle de deuda), us-core-account (cuentas disponibles), us-bs-ohpay (pago OhPay), us-bs-ahorramas (pago Ahorramas), us-gateway-processor-entity (procesador).

```mermaid
graph TB
    subgraph "us-domain-payment-toh: Orquestacion de Pagos"
        DET["GET /details"]
        OHPAY["POST /ohpay"]
        AHORR["POST /ahorramas"]
        ACCTS["GET /accounts"]
        DEBIT["POST /debit/billing"]
        VALID["POST /validation/next-step"]
    end

    subgraph "Integraciones Externas"
        FOH["FOH API<br/>Detalle deuda"]
        BS_OH["us-bs-ohpay<br/>Pago OhPay"]
        BS_AH["us-bs-ahorramas<br/>Pago Ahorramas"]
        CORE_ACC["us-core-account<br/>Cuentas"]
        PROC["us-gateway-processor<br/>Procesador"]
    end

    DET --> FOH
    OHPAY --> BS_OH & FOH
    AHORR --> BS_AH & FOH
    ACCTS --> CORE_ACC
    DEBIT --> FOH & PROC

    style DET fill:#339af0,color:#fff
    style OHPAY fill:#339af0,color:#fff
    style AHORR fill:#339af0,color:#fff
```

**Endpoints:**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| GET | `/domain/payment/toh/v2/details` | Payment | Detalle pago -> FOH |
| POST | `/domain/payment/toh/v2/ahorramas` | Payment | Pago Ahorramas -> FOH |
| POST | `/domain/payment/toh/v2/ohpay` | Payment | Pago OhPay -> FOH |
| GET | `/domain/payment/toh/v2/accounts` | Payment | Cuentas -> Core |
| POST | `/domain/payment/toh/v2/debit/billing` | Payment | Debito automatico -> FOH |
| GET | `/domain/payment/toh/v2/debit/confirmation/{orderNumber}` | Payment | Confirmar debito |
| POST | `/domain/payment/toh/v2/validation/next-step` | PaymentValidation | Siguiente paso validacion |

**Integraciones (desde application-dev.properties):**
- **FOH API:** `https://apis.tarjetaoh.com.pe/qas/` (client-id, channel-code: 14)
- `us-bs-ahorramas-service` (10.104.13.39:8080) - servicio business Ahorramas
- `us-bs-ohpay-service` (10.104.6.155:8080) - servicio business OhPay
- `us-core-account-service` (10.104.11.137:8080) - servicio core cuentas
- `us-gateway-processor-entity-service` (10.104.3.29:8080) - procesador de entidad
- Web view payment URL: `http://qas-enlinea.bolsadetrabajooh.pe/tarjeta-credito/pagar/pago-anticipado`

**Configuracion:**
- HTTP Client TTL: 5s
- Ahorramas code: 1

**Servicios @Service (4 clases):**
- PaymentServiceImpl, PaymentValidationServiceImpl, CoreAccountServiceImpl, BuildRequest

---

### 5.4 Servicio Externo

---

#### 5.4.1 us-ext-foh (Adaptador Legacy FOH)

| Campo | Valor |
|-------|-------|
| **artifactId** | `foh` |
| **groupId** | `pe.indigital.tunki.ext` |
| **Spring Boot** | **2.3.12.RELEASE** |
| **Java** | **1.8** |
| **Puerto** | 8080 |
| **Base Path** | `/foh` |
| **Servlet Container** | **Jetty** (no Tomcat) |

**Proposito de Negocio:** Servicio **legacy CRITICO** y el de mayor riesgo tecnico. Es el **adaptador central** entre el ecosistema Tunki y los 9 servicios core internos. Originalmente fue el unico punto de contacto con los core services, pero a medida que crecio el ecosistema, algunos servicios (foundation lib) empezaron a integrar directo con core-customer y gateway-auth, dejando a ext-foh como adaptador para las operaciones mas complejas (cash-out, notificaciones, interoperabilidad).

**Scope v3:** **ELIMINADO completamente**. Es el componente de mayor riesgo por ser Java 1.8 / Spring Boot 2.x. En v3, cada MS integra directamente con los core services que necesita. Las 9 integraciones de ext-foh se distribuyen en los 12 MS v3.

**Relacion con flujo de negocio:** ext-foh NO es un flujo de negocio en si, sino un **servicio de infraestructura** que habilita flujos de negocio al proveer acceso a:
- **Cash-out:** Incorporacion, confirmacion y notificacion de retiros de efectivo
- **Notificaciones:** Transacciones, interoperabilidad, desembolsos
- **Datos de usuario:** Consulta y actualizacion (email, telefono)
- **Pub/Sub:** Eventos de operaciones completadas/fallidas, transferencias interoperabilidad

```mermaid
graph TB
    subgraph "us-ext-foh: Adaptador Legacy"
        FOH_CTRL["FohController<br/>user data, email, phone"]
        NOTIF["NotificationRestAdapter<br/>disbursements, transactions<br/>interoperability"]
        MON["MonitorController<br/>processor data"]
    end

    subgraph "9 Core Services"
        CS1["us-core-customer<br/>(5s timeout)"]
        CS2["us-core-account<br/>(100s timeout)"]
        CS3["us-core-operation<br/>(100s timeout)"]
        CS4["us-core-user<br/>(5s timeout)"]
        CS5["us-core-worker<br/>(100s timeout)"]
        CS6["us-core-commerce<br/>(100s timeout)"]
        CS7["us-component-notification<br/>(100s timeout)"]
        CS8["us-component-cache<br/>(5s timeout)"]
        CS9["us-ux-customer-profile<br/>(5s timeout)"]
    end

    subgraph "GCP Pub/Sub"
        Q1["incorporate-started"]
        Q2["savings-operation-completed"]
        Q3["interop-cce-transfer"]
        Q4["update-phone"]
    end

    FOH_CTRL --> CS1 & CS4 & CS9
    NOTIF --> CS2 & CS3 & CS5 & CS6 & CS7
    MON --> CS8

    NOTIF --> Q1 & Q2 & Q3
    FOH_CTRL --> Q4

    style FOH_CTRL fill:#ff6b6b,stroke:#e03131,color:#fff
    style NOTIF fill:#ff6b6b,stroke:#e03131,color:#fff
    style MON fill:#ff6b6b,stroke:#e03131,color:#fff
```

**Endpoints:**
| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| GET | `/foh/data-user` | FohController | Datos de usuario |
| PUT | `/foh/user-email` | FohController | Actualizar email |
| PUT | `/foh/user-phone` | FohController | Actualizar telefono |
| PUT | `/foh/disbursements` | NotificationRestAdapter | Notificar desembolso |
| POST | `/foh/transaction` | NotificationRestAdapter | Notificar transaccion |
| POST | `/foh/interoperability-transaction` | NotificationRestAdapter | Transaccion interop |
| GET | `/foh/data-user` | NotificationRestAdapter | Datos usuario (notif) |
| GET | `/foh/processor/data-user` | MonitorController | Monitor datos usuario |

**Integraciones con 9 Servicios Core (confirmados via Swagger Codegen):**

| Servicio Core | URL (dev) | Timeouts |
|--------------|-----------|----------|
| `us-core-operation-service` | :8080 | 100s |
| `us-core-account-service` | :8080 | 100s |
| `us-core-worker-service` | :8080 | 100s |
| `us-core-commerce-service` | :8080 (store + commerce) | 100s |
| `us-component-notification-service` | :8080 | 100s |
| `us-core-customer-service` | :8080 | 5s |
| `us-ux-customer-profile-service` | :8080 | 5s |
| `us-component-cache-service` | :8080 | 5s |
| `us-core-user-service` | :8080 | 5s |

**Dependencias unicas:**
- **Jetty** (exclusion de Tomcat) - servidor web embebido
- `spring-boot-starter-hateoas` (HATEOAS links)
- `com.squareup.retrofit2:retrofit` + OkHttp
- `tunki-pubsub` (GCP Pub/Sub)
- `spring-data-redis` (Jedis)
- Swagger Codegen (9 contratos JSON -> modelos Java)
- Spring Cloud Greenwich

**GCP Pub/Sub Queues:**
- `incorporate-started-publish` (cash-out incorporate started)
- `ehost-incorporate-completed-publish` (cash-out incorporate completed)
- `savings-operation-completed-publish` / `savings-operation-failed-publish`
- `interoperability-cce-transfer-completed-publish` (v1 + v2)
- `interoperability-cce-update-phone-publish`

**Servicios @Service (14 clases):**
- CashOutConfirmationServiceImpl, CustomerServiceImpl, UserServiceImpl
- CashOutNotificationServiceImpl, TransactionNotificationServiceImpl
- Proxy adapters: CustomerRestClientAdapter, AccountRestClientAdapter
- CashOutWorkerRestClientAdapter, CashOutNotificationRestClientAdapter
- CashOutCardRestClientAdapter, CashOutCommerceRestClientAdapter
- CashOutOperationRestClientAdapter, CashOutTransactionRestClientAdapter
- ComponentCacheRestClientAdapter, CustomerProfileRestClientAdapter
- TransactionRestClientAdapter, UserRestClientAdapter
- Queue: UpdatePhoneQueueClientAdapter, CashOutIncorporateQueueClientAdapter

---

## 6. Mapa de Integraciones

### 6.1 Servicios Core Internos (consumidos por el ecosistema TOH)

| Servicio Core | Consumido por |
|--------------|---------------|
| `us-core-customer-service` | Foundation lib (todos los MS con auth), us-ext-foh, us-ux-toh |
| `us-core-user-service` | us-ux-cmd-toh-apigee, us-ext-foh |
| `us-core-operation-service` | us-ext-foh |
| `us-core-account-service` | us-ext-foh, us-domain-payment-toh |
| `us-core-worker-service` | us-ext-foh |
| `us-core-commerce-service` | us-ext-foh |
| `us-component-notification-service` | us-ext-foh |
| `us-component-cache-service` | us-ext-foh |
| `us-ux-customer-profile-service` | us-ux-cmd-toh-apigee, us-ext-foh |
| `us-component-cmd-otp-service` | us-ux-cmd-toh-apigee, us-ux-details-toh, us-ux-operations-toh |

### 6.2 FOH API (Financiera OH)

| Base URL | Consumido por |
|----------|---------------|
| `https://apis-saas-qas.financieraoh.local/` | us-gateway-cmd-toh, us-gateway-qry-toh, us-gateway-auth-foh, us-gateway-qry-ahorroh, us-domain-operations-toh |
| `https://apis.tarjetaoh.com.pe/qas/` | us-gateway-qry-toh-eecc, us-domain-details-toh, us-domain-payment-toh |

### 6.3 Servicios Business (solo domain-payment)

| Servicio | URL (dev) |
|----------|-----------|
| `us-bs-ahorramas-service` | 10.104.13.39:8080 |
| `us-bs-ohpay-service` | 10.104.6.155:8080 |
| `us-gateway-processor-entity-service` | 10.104.3.29:8080 |

### 6.4 Cadenas de Llamadas (UX -> Gateway -> Domain/FOH)

```
Pagos:
  us-ux-payment-toh -> us-domain-payment-toh -> FOH API / us-bs-ahorramas / us-bs-ohpay / us-core-account

Detalles Tarjeta:
  us-ux-details-toh -> us-domain-details-toh -> FOH API
                    -> us-component-cmd-otp (OTP validation)

PIN:
  us-ux-operations-toh -> us-domain-operations-toh -> FOH API
                       -> us-component-cmd-otp (OTP validation)

Comandos TC:
  us-ux-cmd-toh-apigee -> us-gateway-cmd-toh-apigee-private -> FOH API

Consultas TC:
  us-ux-qry-toh-apigee-private -> us-gateway-qry-toh-apigee-private -> FOH API

EECC:
  us-ux-qry-toh-eecc-apigee -> us-gateway-qry-toh-eecc-apigee -> FOH API

Ahorroh:
  us-ux-ahorroh -> us-gateway-qry-ahorroh -> FOH API

Productos:
  us-ux-toh -> us-gateway-qproducts-toh -> FOH API (con cache Redis)

Auth (transversal):
  Todos los MS con Foundation lib -> us-gateway-auth-foh -> FOH API (OAuth2 token)
```

### 6.5 Journey del Usuario — Flujo Completo AS-IS

El siguiente diagrama muestra el recorrido tipico de un usuario de Tarjeta OH en la app, y que microservicios se activan en cada paso:

```mermaid
journey
    title Journey del Usuario Tarjeta OH
    section Abrir Tarjeta OH
      Ver catalogo de productos: 5: us-ux-toh, gw-qproducts
      Ver saldo y deuda actual: 5: us-ux-qry-toh, gw-qry-toh
      Ver movimientos recientes: 5: us-ux-qry-toh, gw-qry-toh
      Ver banners de campanas: 5: us-ux-qry-toh, gw-qry-toh
    section Consultar Estado de Cuenta
      Ver ciclos de facturacion: 3: us-ux-qry-eecc, gw-qry-eecc
      Ver detalle consolidado: 3: us-ux-qry-eecc, gw-qry-eecc
      Descargar PDF: 3: us-ux-qry-eecc, gw-qry-eecc
    section Pagar Tarjeta
      Ver detalle de deuda: 4: us-ux-payment, dm-payment
      Seleccionar fuente de pago: 4: us-ux-payment, dm-payment
      Validar y ejecutar pago: 2: us-ux-payment, dm-payment, FOH
    section Pedir Credito Efectivo
      Tap banner campana: 4: us-ux-cmd-toh, gw-cmd-toh
      Simular credito: 4: us-ux-cmd-toh, gw-cmd-toh
      Validar cuenta destino: 3: us-ux-cmd-toh, gw-cmd-toh
      Solicitar credito: 2: us-ux-cmd-toh, gw-cmd-toh, FOH
    section Cambiar PIN
      Solicitar OTP: 3: us-ux-operations, dm-operations
      Cambiar PIN: 2: us-ux-operations, dm-operations, FOH
```

### 6.6 Distribucion de Features SIP por Microservicio AS-IS

```mermaid
graph TB
    subgraph "15 Features SIP"
        F01["#01 Vista Producto"]
        F02["#02 Activacion"]
        F03["#03 Config Permisos"]
        F04["#04 Cambio PIN"]
        F05["#05 Datos Tarjeta Titular"]
        F06["#06 Datos Tarjeta Adicional"]
        F07["#07 Estado de Cuenta"]
        F09["#09 Pago Debito SIP"]
        F10["#10 Pago AhorraMas"]
        F11["#11 Pago Otra Entidad"]
        F12["#12 Pase a Cuotas"]
        F13["#13 Aplazalo"]
        F14["#14 Credito Efectivo"]
        F15["#15 Maxicash"]
        F16["#16 Incremento Linea"]
    end

    subgraph "MS que concentran MULTIPLES features"
        CMD["us-ux-cmd-toh-apigee<br/>11 features"]
        QRY["us-ux-qry-toh-apigee<br/>8 features"]
    end

    subgraph "MS especializados (1-3 features)"
        PAY["us-ux-payment-toh<br/>3 features"]
        OPS["us-ux-operations-toh<br/>1 feature"]
        DET["us-ux-details-toh<br/>2 features"]
        EECC["us-ux-qry-toh-eecc<br/>1 feature"]
        TOH["us-ux-toh<br/>1 feature"]
        AHO["us-ux-ahorroh<br/>1 feature"]
    end

    F02 & F03 & F09 & F10 & F11 & F12 & F13 & F14 & F15 & F16 --> CMD
    F01 & F03 & F07 & F12 & F13 & F15 --> QRY
    F09 & F10 & F11 --> PAY
    F04 --> OPS
    F05 & F06 --> DET
    F07 --> EECC

    style CMD fill:#ff6b6b,stroke:#e03131,color:#fff
    style QRY fill:#ffa94d,stroke:#e8590c,color:#fff
```

> **Problema principal AS-IS:** `us-ux-cmd-toh-apigee` concentra **11 de 15 features** (73%) y `us-ux-qry-toh-apigee` concentra **8 features** de lectura. En v3, estas features se distribuyen en 14 MS especializados por scope de negocio.

---

## 7. Patrones Comunes

### 7.1 Foundation Library (`foundation-toh-spring-boot-httpclient`)

Usado por: us-ux-cmd, us-ux-qry, us-ux-details, us-ux-payment, us-gateway-cmd, us-gateway-qry, us-domain-payment

**Funcionalidad:**
- **SipCardExecutor pattern:** HTTP client wrapping con sesion FOH automatica
- **Auto-auth:** Obtiene token OAuth2 de `us-gateway-auth-foh`, cachea en Redis (TTL: 250s)
- **Customer resolution:** Resuelve customer ID via `us-core-customer-service`
- **Postman Mock Server:** Soporte para mock en dev/qa/local (chain-mock-apps)
- **Config:** `foundation.httpclient.ttl` (5-15s), `foundation.redis.ttl` (250s)

### 7.2 Exception Handler (`exception-handler`)

Dos tipos de respuesta:
- **`UX`**: Respuesta formateada para frontend (usada por capa UX)
- **`SIMPLE`**: Respuesta simple (usada por capa Gateway)

Mensaje sanitizado: "Algo inesperado ocurrio. Estamos trabajando para solucionarlo."

### 7.3 Encriptacion

Multiples mecanismos:
- **tunki-encrypt-util:** AES + RSA para encriptacion general
- **sip encryption:** Encriptacion especifica SIP
- **JWT:** Firma de tokens (us-gateway-cmd, us-domain-details, us-domain-operations)
- **Obfuscate:** Ofuscacion de datos sensibles en logs

### 7.4 Timeouts (PROBLEMA CRITICO)

| Capa | HTTP Client TTL | Connect/Read/Write Timeout |
|------|----------------|---------------------------|
| UX (foundation) | 5s | N/A (usa foundation lib) |
| Gateway (foundation) | 15s | N/A |
| Gateway (directo FOH) | N/A | **100s / 100s / 100s** |
| us-ux-toh (directo) | N/A | **100s** (gateway-foh, auth, qproducts, ahorroh) |
| us-ux-toh (customer) | N/A | **600s** (10 minutos!) |

> **CRITICO:** Los timeouts de 100s en las integraciones directas con FOH son excesivamente altos. Un request lento bloquea el thread por hasta 100 segundos. Sin circuit breaker (excepto us-ux-operations-toh), un servicio FOH lento causa cascading failures.

### 7.5 Redis

| Tipo | Implementacion | Usado por |
|------|---------------|-----------|
| Foundation auth cache | Jedis (via foundation lib) | Todos con foundation lib |
| Application cache | Spring @Cacheable + Jedis | us-ux-toh |
| Product cache | Spring Data Redis | us-gateway-qproducts-toh |
| Distributed cache | **Redisson** | us-gateway-qry-toh-apigee-private |

### 7.6 Virtual Threads

Habilitado en 7 de 18 servicios:
- us-ux-cmd-toh-apigee, us-ux-qry-toh-eecc-apigee, us-ux-details-toh
- us-gateway-cmd-toh-apigee-private, us-gateway-qry-toh-eecc-apigee
- us-domain-details-toh, us-domain-operations-toh

> **Nota:** No habilitado en los servicios mas criticos: us-ux-qry-toh-apigee-private, us-gateway-qry-toh-apigee-private, us-ux-toh

---

## 8. Hallazgos Criticos para Migracion

### 8.1 Deuda Tecnica

| # | Hallazgo | Impacto | Afecta |
|---|----------|---------|--------|
| 1 | **us-ext-foh en Java 1.8 / SB 2.x** | Incompatible con Java 21, sin virtual threads, sin records, sin sealed classes | Todo el ecosistema (9 core services) |
| 2 | **Timeouts de 100s uniformes** | Cascading failures, threads bloqueados | 14 de 18 servicios |
| 3 | **Solo 1/18 con circuit breaker** | Sin proteccion contra fallos de FOH | 17 de 18 servicios |
| 4 | **Virtual threads inconsistente** | Mezcla de threading models | 11 de 18 sin virtual threads |
| 5 | **No Spring Security en ningun servicio** | Seguridad delegada completamente a Apigee | Todos |
| 6 | **Typo en package name** | `pe.indigital.tunki.domian` en us-domain-operations-toh | Domain operations |
| 7 | **Credenciales en configs** | RSA keys, AES passwords como defaults en yml | Multiples servicios |
| 8 | **us-ux-toh: customer timeout 600s** | 10 minutos de timeout para un servicio | us-ux-toh |

### 8.2 Complejidad de los Servicios

| Servicio | Controllers | @Service Classes | Endpoints | Complejidad |
|----------|-------------|-----------------|-----------|------------|
| us-ux-cmd-toh-apigee | 16 | 22 | ~22 | **Alta** |
| us-ux-qry-toh-apigee-private | 15 | 22+ | ~20 | **Alta** |
| us-gateway-cmd-toh-apigee-private | 13 | 18 | ~15 | **Alta** |
| us-gateway-qry-toh-apigee-private | 14 | 23 | ~14 | **Alta** |
| us-gateway-qry-toh-eecc-apigee | 2 | 2 | ~11 | Media |
| us-ext-foh | 3 | 14+ | ~8 | **Alta** (legacy) |
| us-ux-payment-toh | 2 | 3 | 7 | Media |
| us-domain-payment-toh | 2 | 4 | 7 | Media |
| us-ux-operations-toh | 1 | 6 | 1 | Baja |
| us-ux-qry-toh-eecc-apigee | 2 | 3 | 6 | Baja |
| us-ux-details-toh | 1 | 4 | 1 | Baja |
| us-ux-ahorroh | 1 | 2 | 3 | Baja |
| us-gateway-auth-foh | 3 | 1 | 4 | Baja |
| us-gateway-qproducts-toh | 1 | 3 | 2 | Baja |
| us-gateway-qry-ahorroh | 3 | 2 | 3 | Baja |
| us-domain-details-toh | 1 | 3 | 1 | Baja |
| us-domain-operations-toh | 1 | 3 | 1 | Baja |
| us-ux-toh | 2 | 5 | 5 | Media (legacy) |

### 8.3 Endpoints v0 (Legacy) a Deprecar

Los endpoints v0 son "raw" passthrough sin transformacion de datos UX:

- `/c-toh/v0/payment` -> Migrar a v1 (us-ux-cmd-toh-apigee)
- `/c-toh/v0/otp` -> Migrar a v1
- `/c-toh/v0/block-card` -> Migrar a v1
- `/c-toh/v0/associate-card` -> Migrar a v1
- `/c-toh/v0/config` -> Migrar a v1
- `/q-toh/v0/config` -> Migrar a v1 (us-ux-qry-toh-apigee-private)
- `/q-toh/v0/installment-plans` -> Migrar a v1
- `/q-toh/v0/payment-detail` -> Migrar a v1
- `/q-toh/v0/transactions` -> Migrar a v1
- `/q-toh/v0/review-card` -> Migrar a v1
- `/q-cards-toh/v0/card-statements/details` -> Migrar a v1

### 8.4 Foundation Libraries Inventory

| Library | Version | Usado por |
|---------|---------|-----------|
| `foundation-toh-spring-boot-httpclient` | (bundled) | 7 servicios (UX cmd/qry/details/payment, GW cmd/qry, Domain payment) |
| `lib-foundation-toh` | 1.2.3-1.2.5 | 3 servicios (UX eecc, GW eecc, Domain details) |
| `sip` | 3.3.0 | 5 servicios (UX ahorroh/operations, GW qproducts/ahorroh, Domain operations) |
| `encryption` | 3.3.0 | 4 servicios (UX ahorroh/operations, GW qproducts/ahorroh, Domain operations) |
| `foh-response-validator` | 3.17.0 | 4 servicios (UX ahorroh, GW ahorroh, Domain operations/payment) |
| `exception-handler` | 3.17.0 | 8 servicios (todos UX + algunos gateway) |
| `tunki-encrypt-util` | 2.1.1 | 4 servicios |
| `tunki-common` | 1.5.0 | 2 servicios (UX cmd, GW ahorroh) |
| `obfuscate` | (version in parent) | 2 servicios (GW cmd, Domain operations) |
| `tunki-pubsub` | (version in parent) | 2 servicios (ext-foh, GW qry-toh) |

### 8.5 Recomendaciones para Migracion v3

1. **us-ext-foh PRIMERO:** Migrar de Java 8 a Java 21+ es blocker. Cada MS v3 integra directamente con core services, eliminando us-ext-foh.

2. **Timeouts por endpoint:** Reemplazar los 100s globales con 4 tiers: 3s (queries simples), 5s (queries complejas), 10s (comandos), 15s (operaciones batch).

3. **Circuit Breaker universal:** Resilience4j en TODOS los MS, no solo us-ux-operations-toh.

4. **Unificar foundation libraries:** Actualmente hay 3 variantes (foundation-toh-httpclient, lib-foundation-toh, sip+encryption). Consolidar en una unica libreria.

5. **Virtual Threads universal:** Habilitar en todos los MS (actualmente solo 7/18).

6. **Eliminar endpoints v0:** Los 11 endpoints v0 legacy deben migrarse a v1+ antes de consolidar.

7. **Consolidar Redis:** 3 implementaciones distintas (Jedis, Redisson, Spring Data Redis). Unificar en una sola.

---

## 9. Antes y Despues Tecnico: AS-IS vs TO-BE (v3)

Esta seccion presenta una comparacion tecnica exhaustiva entre la arquitectura actual (18 microservicios en 4 capas) y la arquitectura propuesta v3 (14 microservicios flat por scope de negocio). Cada dimension tecnica se analiza con metricas concretas del estado actual documentado en este mismo documento.

### 9.1 Vista General de la Transformacion

```mermaid
graph TB
    subgraph before ["ANTES (AS-IS)"]
        direction TB
        B_APP["📱 App"] --> B_APIGEE["Apigee"]
        B_APIGEE --> B_UX["8 UX BFF"]
        B_UX --> B_GW["6 Gateways"]
        B_GW --> B_FOH["FOH API"]
        B_UX --> B_DM["3 Domain"]
        B_DM --> B_FOH
        B_EXT["1 ext-foh<br/>Java 1.8"] --> B_CORE["9 Core Services"]

        B_REDIS_J["Redis Jedis"]
        B_REDIS_R["Redis Redisson"]
        B_REDIS_S["Redis Spring Data"]
        B_MYSQL[("MySQL")]
    end

    subgraph after ["DESPUES (TO-BE v3)"]
        direction TB
        A_APP["📱 App"] --> A_APIGEE["Apigee"]
        A_APIGEE --> A_PROD["🟠 4 Producto"]
        A_APIGEE --> A_NEG["🔵 4 Negocio"]
        A_APIGEE --> A_SUB["🟣 4 Sub-Producto"]

        A_PROD & A_NEG & A_SUB --> A_CORE["8 Core Services"]

        A_MONGO[("MongoDB 7.x<br/>12 databases")]
        A_REDIS["Redis Cluster<br/>+ Caffeine L1"]
    end

    before -.->|"Migracion v3<br/>18 → 14 MS<br/>4 capas → 1 capa<br/>~120 ep → ~65 ep"| after

    style B_EXT fill:#ff6b6b,stroke:#e03131,color:#fff
    style B_MYSQL fill:#ff6b6b,stroke:#e03131,color:#fff
    style A_PROD fill:#ff922b,stroke:#e8590c,color:#fff
    style A_NEG fill:#339af0,stroke:#1c7ed6,color:#fff
    style A_SUB fill:#b197fc,stroke:#7950f2,color:#fff
    style A_MONGO fill:#00684a,stroke:#004d40,color:#fff
    style A_REDIS fill:#51cf66,stroke:#2b8a3e,color:#fff
```

### 9.2 Comparacion Tecnica Completa

| Dimension Tecnica | AS-IS (Actual) | TO-BE (v3) | Impacto |
|-------------------|----------------|------------|---------|
| **Microservicios** | 18 activos + 1 vacio | 12 por scope de negocio | -33% servicios, +100% cohesion |
| **Capas arquitectonicas** | 4 (UX → Gateway → Domain → Core/FOH) | 1 flat (MS → Core Services) | Eliminacion de 10 intermediarios |
| **Hops por request** | 4 hops (App → Apigee → UX → GW → FOH) | 2 hops (App → Apigee → MS → Core) | -50% latencia de red |
| **Runtime** | Java 21 + SB 3.x (17 MS) / **Java 1.8 + SB 2.3** (1 MS) | Java 25 LTS + SB 4.0 (Spring 7) | Runtime unificado, sin legacy |
| **Base de datos** | MySQL (1 MS) + sin DB (17 MS) | MongoDB 7.x (12 databases, 1 por MS) | Persistencia propia por MS |
| **Cache** | 3 implementaciones: Jedis, Redisson, Spring Data Redis | Caffeine L1 (Producto) + Redis Cluster L2 (unificado) | Cache coherente multi-nivel |
| **Timeouts** | 100s uniformes (14 MS) / 600s (1 MS) | 4 tiers per-endpoint: 3s/5s/10s/15s | -93% a -97% reduccion timeout |
| **Circuit Breaker** | 1 de 18 (solo us-ux-operations-toh) | Resilience4j universal en 14/14 MS | 100% cobertura |
| **Virtual Threads** | 7 de 18 (39%) habilitado | 14/14 MS (100%) o Full WebFlux | Threading model consistente |
| **CQRS** | Separacion fisica (cmd vs qry services) | Eliminado — cada MS maneja su read/write | Sin duplicacion de servicios |
| **Foundation Libs** | 3 variantes (foundation-toh, lib-foundation, sip) | 2 libs unificadas: `sip-encrypt-util`, `sip-exception-handler` | -66% fragmentacion |
| **Idempotencia** | Ninguna implementacion | X-Idempotency-Key + MongoDB TTL 24h | Proteccion contra duplicados |
| **Distributed Lock** | Ninguna implementacion | Redis SETNX + TTL 30s por usuario | Concurrencia controlada |
| **Outbox Pattern** | No existe | MongoDB Change Streams (~50ms latencia) | Consistencia eventual garantizada |
| **Autenticacion FOH** | Gateway dedicado (us-gateway-auth-foh) | Embebido en Foundation lib de cada MS | Sin servicio extra |
| **Endpoints** | ~120+ (muchos v0 legacy, duplicados) | 62 bien definidos con convencion unica | -48% endpoints, 0% duplicados |
| **Pub/Sub** | Ad-hoc (solo 2 MS: ext-foh, gw-qry-toh) | MongoDB Change Streams + GCP Pub/Sub | Event-driven por diseno |

### 9.3 Topologia de Servicios: Antes vs Despues

#### ANTES: Cadena de 4 capas con CQRS fisico

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App Movil
    participant Apigee as 🌐 Apigee
    participant UX as UX BFF<br/>(us-ux-cmd-toh)
    participant Foundation as Foundation Lib
    participant GWAuth as GW Auth<br/>(us-gw-auth-foh)
    participant Redis as Redis (Jedis)
    participant CoreCust as us-core-customer
    participant GWCmd as GW Command<br/>(us-gw-cmd-toh)
    participant FOH as FOH API

    Note over App,FOH: ANTES: 4 hops, 100s timeouts, sin circuit breaker
    App->>Apigee: POST /c-toh/v1/payment/ohpay
    Apigee->>UX: Forward (hop 1)

    rect rgb(255, 235, 235)
        Note over UX,CoreCust: Auth + Customer Resolution (por CADA request)
        UX->>Foundation: SipCardExecutor.execute()
        Foundation->>Redis: GET foh_token
        alt Token expired
            Foundation->>GWAuth: POST /gateway/auth-foh (hop 2a)
            GWAuth->>FOH: OAuth2 client_credentials
            FOH-->>GWAuth: access_token
            GWAuth-->>Foundation: Token
            Foundation->>Redis: SET foh_token TTL=250s
        end
        Foundation->>CoreCust: GET customer (hop 2b)
        CoreCust-->>Foundation: Customer data
    end

    UX->>GWCmd: POST /gateway/v1/ctoh/payment (hop 3)
    GWCmd->>FOH: POST payment (hop 4)
    Note over GWCmd,FOH: Timeout: 100s!<br/>Sin Circuit Breaker!
    FOH-->>GWCmd: Response
    GWCmd-->>UX: Simple format
    UX-->>Apigee: UX format
    Apigee-->>App: 200 OK
    Note over App,FOH: Latencia total: 4 hops + auth + customer = ~800ms-2s (happy path)
```

#### DESPUES: Flat con integracion directa

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App Movil
    participant Apigee as 🌐 Apigee
    participant MS as 🔵 ux-payments<br/>(MS unico)
    participant Redis as 🔴 Redis Cluster
    participant Mongo as 🍃 MongoDB
    participant CoreAcc as us-core-account
    participant CoreOps as us-core-operation
    participant CoreUser as us-core-user
    participant PubSub as ☁️ Pub/Sub

    Note over App,PubSub: DESPUES: 2 hops, per-endpoint timeout, circuit breaker
    App->>Apigee: POST /bs-sip-toh-payments/v1/debit-card<br/>X-Idempotency-Key: idem-123
    Apigee->>MS: Forward (hop 1)

    rect rgb(235, 255, 235)
        Note over MS,Redis: Idempotency + Distributed Lock
        MS->>Redis: SETNX lock:user:12345 TTL=30s
        MS->>Mongo: CHECK idempotency_key = idem-123
        Note over MS: Key no existe → primera ejecucion
    end

    rect rgb(235, 235, 255)
        Note over MS,CoreOps: Integracion directa con core (hop 2)
        MS->>CoreAcc: GET cuentas del cliente
        Note over MS,CoreAcc: @EndpointTimeout(5s)<br/>Circuit Breaker: ON
        CoreAcc-->>MS: Cuentas disponibles
        MS->>CoreOps: POST ejecutar pago
        Note over MS,CoreOps: @EndpointTimeout(10s)<br/>Circuit Breaker: ON
        CoreOps-->>MS: Pago confirmado
    end

    MS->>Mongo: INSERT payment_transaction + idempotency_key (TTL 24h)
    MS->>Redis: DEL lock:user:12345
    MS->>CoreUser: POST OTP confirmacion
    MS-->>Apigee: 200 OK
    Apigee-->>App: Payment confirmed

    Note over Mongo,PubSub: Outbox asincrono (Change Streams ~50ms)
    Mongo-->>PubSub: Domain Event: PaymentCompleted

    Note over App,PubSub: Latencia total: 2 hops = ~200ms-500ms (happy path)
```

### 9.4 Capa de Datos: Antes vs Despues

```mermaid
graph TB
    subgraph before ["ANTES: Datos"]
        direction TB
        B1["MySQL<br/>(solo us-ux-toh)<br/>HikariCP min:2 max:10"]
        B2["Redis Jedis<br/>(us-ux-toh, ext-foh, gw-auth)"]
        B3["Redis Redisson<br/>(gw-qry-toh)"]
        B4["Redis Spring Data<br/>(gw-qproducts)"]
        B5["Redis via Foundation<br/>(7 servicios)<br/>Solo auth token cache"]
        B6["Sin persistencia<br/>(10 servicios)"]
        B7["GCP Pub/Sub ad-hoc<br/>(solo 2 MS)"]
    end

    subgraph after ["DESPUES: Datos"]
        direction TB
        A1[("MongoDB 7.x<br/>Replica Set<br/>12 databases<br/>(1 por MS)")]
        A2["Redis Cluster 7.x<br/>6 nodos<br/>Cache L2 unificado"]
        A3["Caffeine L1<br/>(solo 4 MS Producto)<br/>In-memory, TTL cortos"]
        A4["MongoDB Change Streams<br/>Outbox pattern (~50ms)<br/>Write-heavy MS"]
        A5["GCP Pub/Sub<br/>Domain events<br/>Cross-MS communication"]
    end

    B1 -.->|"Eliminado"| A1
    B2 & B3 & B4 & B5 -.->|"Unificado"| A2
    B6 -.->|"Cada MS con DB propia"| A1
    B7 -.->|"Event-driven universal"| A4 & A5

    style B1 fill:#ff6b6b,stroke:#e03131,color:#fff
    style B6 fill:#ff6b6b,stroke:#e03131,color:#fff
    style A1 fill:#00684a,stroke:#004d40,color:#fff
    style A2 fill:#51cf66,stroke:#2b8a3e,color:#fff
    style A3 fill:#ffd43b,stroke:#fab005,color:#333
```

**Cambios clave en la capa de datos:**

| Aspecto | AS-IS | TO-BE | Justificacion tecnica |
|---------|-------|-------|----------------------|
| **Persistencia** | 1 MySQL (us-ux-toh), 17 sin DB propia | 12 MongoDB databases (1 por MS) | Cada MS es dueno de sus datos (Database-per-Service pattern) |
| **Schema management** | Flyway (deshabilitado) + DDL auto | MongoDB schemas flexibles, validacion por app | Sin migraciones de schema, evoluciona con el codigo |
| **Cache auth tokens** | Redis Jedis TTL 250s via Foundation | Eliminado — auth embebido en cada MS | Sin round-trip extra para auth |
| **Cache de producto** | Spring @Cacheable Jedis (TTL 600s) | Caffeine L1 (2-10min) + Redis L2 (30-60min) | Reduccion de network calls con cache local |
| **Idempotency store** | No existe | MongoDB collection con TTL index 24h | Proteccion nativa contra requests duplicados |
| **Audit trail** | No existe (excepto logs) | MongoDB collection por MS para trazabilidad | Compliance y debugging post-mortem |
| **Event sourcing** | Ad-hoc Pub/Sub (2 MS) | MongoDB Change Streams → Pub/Sub | Outbox pattern garantiza at-least-once delivery |

### 9.5 Resiliencia: Antes vs Despues

```mermaid
graph LR
    subgraph before ["ANTES: Resiliencia"]
        direction TB
        RB1["Circuit Breaker<br/>✅ 1/18 MS<br/>(solo operations-toh)"]
        RB2["Timeouts<br/>⚠️ 100s uniformes<br/>(14/18 MS)"]
        RB3["Retry<br/>❌ No implementado"]
        RB4["Bulkhead<br/>❌ No implementado"]
        RB5["Rate Limit<br/>⚠️ Solo en Apigee"]
        RB6["Idempotency<br/>❌ No implementado"]
        RB7["Distributed Lock<br/>❌ No implementado"]
    end

    subgraph after ["DESPUES: Resiliencia"]
        direction TB
        RA1["Circuit Breaker<br/>✅ 14/14 MS<br/>(Resilience4j)"]
        RA2["@EndpointTimeout<br/>✅ 4 tiers<br/>3s / 5s / 10s / 15s"]
        RA3["Retry<br/>✅ Resilience4j<br/>max 2, exponential backoff"]
        RA4["Bulkhead<br/>✅ Resilience4j<br/>Thread isolation per-core"]
        RA5["Rate Limit<br/>✅ Apigee + App-level"]
        RA6["Idempotency<br/>✅ X-Idempotency-Key<br/>MongoDB TTL 24h"]
        RA7["Distributed Lock<br/>✅ Redis SETNX<br/>TTL 30s per-user"]
    end

    RB1 -.-> RA1
    RB2 -.-> RA2
    RB3 -.-> RA3
    RB4 -.-> RA4
    RB5 -.-> RA5
    RB6 -.-> RA6
    RB7 -.-> RA7

    style RB1 fill:#ff6b6b,stroke:#e03131,color:#fff
    style RB2 fill:#ff6b6b,stroke:#e03131,color:#fff
    style RB3 fill:#ff6b6b,stroke:#e03131,color:#fff
    style RB4 fill:#ff6b6b,stroke:#e03131,color:#fff
    style RB6 fill:#ff6b6b,stroke:#e03131,color:#fff
    style RB7 fill:#ff6b6b,stroke:#e03131,color:#fff
    style RA1 fill:#51cf66,stroke:#2b8a3e,color:#fff
    style RA2 fill:#51cf66,stroke:#2b8a3e,color:#fff
    style RA3 fill:#51cf66,stroke:#2b8a3e,color:#fff
    style RA4 fill:#51cf66,stroke:#2b8a3e,color:#fff
    style RA6 fill:#51cf66,stroke:#2b8a3e,color:#fff
    style RA7 fill:#51cf66,stroke:#2b8a3e,color:#fff
```

**Analisis de impacto en resiliencia:**

| Patron | AS-IS | TO-BE | Formula de mejora |
|--------|-------|-------|-------------------|
| **Circuit Breaker** | 5.5% cobertura (1/18) | 100% cobertura (12/12) | +94.5% servicios protegidos |
| **Timeout maximo** | 600s (us-ux-toh→customer) | 15s (Tier 4: multi-step) | Reduccion de 40x en worst case |
| **Timeout tipico** | 100s (connect + read + write) | 5s (Tier 2: direct reads) | Reduccion de 20x en caso tipico |
| **Thread blocking** | Thread bloqueado hasta 100s sin proteccion | Bulkhead aisla failures + timeout agresivo | Eliminacion de cascading failures |
| **Requests duplicados** | Sin proteccion — pagos duplicados posibles | X-Idempotency-Key con dedup automatico | Eliminacion de transacciones duplicadas |
| **Concurrencia** | Sin control — race conditions posibles | Redis SETNX lock por usuario + TTL | 1 operacion a la vez por usuario/recurso |

### 9.6 Stack Tecnologico: Antes vs Despues

```mermaid
graph TB
    subgraph before ["ANTES: Stack"]
        direction LR
        subgraph runtime_b ["Runtime"]
            J8["Java 1.8<br/>(1 MS: ext-foh)"]
            J21["Java 21<br/>(17 MS)"]
            SB2["Spring Boot 2.3<br/>(1 MS)"]
            SB3["Spring Boot 3.4-3.5<br/>(17 MS)"]
        end
        subgraph threading_b ["Threading"]
            VT_ON["Virtual Threads ON<br/>(7 MS / 39%)"]
            VT_OFF["Virtual Threads OFF<br/>(11 MS / 61%)"]
        end
        subgraph libs_b ["Foundation Libs"]
            FL1["foundation-toh-httpclient<br/>(7 MS)"]
            FL2["lib-foundation-toh<br/>(3 MS)"]
            FL3["sip + encryption<br/>(5 MS)"]
            FL4["Retrofit/OkHttp<br/>(2 MS)"]
            FL5["tunki-encrypt-util<br/>(4 MS)"]
        end
    end

    subgraph after ["DESPUES: Stack"]
        direction LR
        subgraph runtime_a ["Runtime"]
            J25["Java 25 LTS<br/>(14/14 MS)"]
            SB4["Spring Boot 4.0<br/>Spring Framework 7<br/>Jakarta EE 11"]
        end
        subgraph threading_a ["Threading"]
            VT_ALL["Virtual Threads<br/>(14/14 MS = 100%)<br/>o Full WebFlux"]
        end
        subgraph libs_a ["Foundation Libs"]
            FL_ENC["sip-encrypt-util<br/>(universal)"]
            FL_EXC["sip-exception-handler<br/>(universal)"]
        end
    end

    J8 & J21 -.-> J25
    SB2 & SB3 -.-> SB4
    VT_ON & VT_OFF -.-> VT_ALL
    FL1 & FL2 & FL3 & FL4 & FL5 -.-> FL_ENC & FL_EXC

    style J8 fill:#ff6b6b,stroke:#e03131,color:#fff
    style SB2 fill:#ff6b6b,stroke:#e03131,color:#fff
    style VT_OFF fill:#ff6b6b,stroke:#e03131,color:#fff
    style J25 fill:#51cf66,stroke:#2b8a3e,color:#fff
    style SB4 fill:#51cf66,stroke:#2b8a3e,color:#fff
    style VT_ALL fill:#51cf66,stroke:#2b8a3e,color:#fff
```

**Cambios de runtime detallados:**

| Componente | AS-IS Version | TO-BE Version | Beneficio tecnico |
|-----------|---------------|---------------|-------------------|
| **JDK** | 1.8 (ext-foh) / 21 (resto) | 25 LTS (universal) | Pattern matching, sealed classes, records, structured concurrency, ZGC generational |
| **Spring Boot** | 2.3.12 (ext-foh) / 3.4-3.5 (resto) | 4.0.x (Spring 7) | AOT compilation, Jakarta EE 11, virtual threads nativo, observability integrada |
| **Spring Security** | Ninguno (0/18 MS) | Per-MS segun necesidad | Seguridad a nivel de aplicacion (no solo Apigee) |
| **HTTP Client** | 4 variantes (Foundation, Retrofit, OkHttp, RestTemplate) | WebClient/RestClient unificado | Un solo HTTP client con interceptors estandar |
| **Serialization** | Jackson (configs inconsistentes entre MS) | Jackson unificado + MongoDB codec | Serializacion consistente, sin coercion de tipos |
| **Build** | Maven 3.x (variado) | Maven 4.x o Gradle 9.x (estandar) | Build reproducible, BOM unificado |
| **Testing** | JUnit 5 + Mockito (variado, sin integracion) | JUnit 5 + Testcontainers (MongoDB, Redis) | Tests de integracion con infra real |

### 9.7 Patron de Comunicacion: Antes vs Despues

| Aspecto | AS-IS | TO-BE |
|---------|-------|-------|
| **Comunicacion sincrona** | UX → Gateway → Domain/FOH (cadena de 3 servicios) | MS → Core Service (directo, 1 hop) |
| **Autenticacion FOH** | Servicio dedicado (us-gateway-auth-foh) + Redis cache 250s | Embebido en Foundation lib del MS, sin servicio extra |
| **Customer resolution** | Foundation lib → us-core-customer (en cada request) | Cache local (Caffeine) + us-core-customer (en cache miss) |
| **Comunicacion asincrona** | GCP Pub/Sub ad-hoc (2/18 MS) | MongoDB Change Streams → GCP Pub/Sub (MS write-heavy) |
| **Event format** | JSON ad-hoc, sin schema registry | CloudEvents con schema validation |
| **Service discovery** | K8s DNS (nombre de servicio hardcodeado en properties) | K8s DNS (mismo mecanismo, nombres mas claros) |
| **Load balancing** | Client-side (ninguno), server-side (K8s service) | Client-side (Spring Cloud LoadBalancer) + K8s service |

### 9.8 Distribucion de Features: Antes vs Despues

```mermaid
graph TB
    subgraph before ["ANTES: Concentracion en 2 mega-servicios"]
        B_CMD["us-ux-cmd-toh<br/>22 endpoints<br/>16 controllers<br/>11 features (73%)"]
        B_QRY["us-ux-qry-toh<br/>20 endpoints<br/>15 controllers<br/>8 features (53%)"]
        B_REST["16 servicios restantes<br/>~78 endpoints<br/>4 features compartidas"]
    end

    subgraph after ["DESPUES: 15 features en 14 MS especializados (v3.3)"]
        direction LR
        subgraph jn_a ["🟡 Journey (1 MS)"]
            A_JN["jn-sip-toh-dispatcher<br/>WebFlux · Routing"]
        end
        subgraph prod_a ["🟠 Producto (3 MS)"]
            A_P1["pd-sip-toh-home<br/>6 ep · 1 feature"]
            A_P2["pd-sip-toh-eecc<br/>8 ep · 1 feature"]
            A_P3["pd-sip-toh-campaigns<br/>5 ep · orquestador"]
        end
        subgraph neg_a ["🔵 Negocio (6 MS)"]
            A_B1["bs-sip-toh-payments<br/>6 ep · 3 features"]
            A_B2["bs-sip-toh-installments<br/>8 ep · 1 feature"]
            A_B3["bs-sip-toh-activation<br/>4 ep · 1 feature"]
            A_B4["bs-sip-toh-card-change-pin<br/>2 ep · 1 feature"]
            A_B5["bs-sip-toh-card-config<br/>3 ep · 1 feature"]
            A_B6["bs-sip-toh-card-cvv-data<br/>4 ep · 2 features"]
        end
        subgraph sub_a ["🟣 Sub-Producto (4 MS)"]
            A_S1["product-sip-toh-cash-credit<br/>6 ep · 1 feature"]
            A_S2["product-sip-toh-cash-advance<br/>3 ep · 1 feature"]
            A_S3["product-sip-toh-defer<br/>5 ep · 1 feature"]
            A_S4["product-sip-toh-credit-line<br/>3 ep · 1 feature"]
        end
    end

    B_CMD -.->|"Fragmentado en 9 MS"| A_B1 & A_B2 & A_B3 & A_B5 & A_B6 & A_S1 & A_S2 & A_S3 & A_S4
    B_QRY -.->|"Fragmentado en 5 MS"| A_P1 & A_B5 & A_B2 & A_S2 & A_S3

    style B_CMD fill:#ff6b6b,stroke:#e03131,color:#fff
    style B_QRY fill:#ff6b6b,stroke:#e03131,color:#fff
    style A_JN fill:#fcc419,stroke:#f59f00,color:#000
    style A_P1 fill:#ff922b,stroke:#e8590c,color:#fff
    style A_P2 fill:#ff922b,stroke:#e8590c,color:#fff
    style A_P3 fill:#ff922b,stroke:#e8590c,color:#fff
    style A_B1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style A_B2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style A_B3 fill:#339af0,stroke:#1c7ed6,color:#fff
    style A_B4 fill:#339af0,stroke:#1c7ed6,color:#fff
    style A_B5 fill:#339af0,stroke:#1c7ed6,color:#fff
    style A_B6 fill:#339af0,stroke:#1c7ed6,color:#fff
    style A_S1 fill:#b197fc,stroke:#7950f2,color:#fff
    style A_S2 fill:#b197fc,stroke:#7950f2,color:#fff
    style A_S3 fill:#b197fc,stroke:#7950f2,color:#fff
    style A_S4 fill:#b197fc,stroke:#7950f2,color:#fff
```

**Metricas de distribucion:**

| Metrica | AS-IS | TO-BE | Mejora |
|---------|-------|-------|--------|
| **Max endpoints por MS** | 22 (us-ux-cmd-toh) | 8 (pd-sip-toh-eecc, bs-sip-toh-installments) | -63% concentracion |
| **Max features por MS** | 11 (us-ux-cmd-toh = 73% del total) | 3 (bs-sip-toh-payments = 20% del total) | -53% acoplamiento |
| **Max controllers por MS** | 16 (us-ux-cmd-toh) | ~4 (estimado por scope) | -75% complejidad |
| **Servicios de complejidad Alta** | 6 de 18 (33%) | 0 de 14 (0%) — todos medianos | Complejidad distribuida |
| **Endpoints totales** | ~120+ (con duplicados v0/v1) | ~65 (sin duplicados) | -46% superficie de API |
| **Endpoints v0 legacy** | 11 passthrough sin transformacion | 0 — todos v1 con convencion /{ms}/v1/ | Eliminacion total de legacy |

### 9.9 Modelo de Autenticacion: Antes vs Despues

| Aspecto | AS-IS | TO-BE |
|---------|-------|-------|
| **Servicio de auth** | `us-gateway-auth-foh` (servicio dedicado) | **Eliminado** — auth embebido en Foundation lib |
| **Token cache** | Redis Jedis, TTL 250s, servicio centralizado | Redis Cluster, TTL configurable, por MS |
| **OAuth2 flow** | client_credentials via gw-auth-foh → FOH | client_credentials directo en Foundation lib → Core |
| **OTP** | Via us-ux-cmd-toh → Foundation → gw-auth → us-core-user | Directo: MS (bs-sip-toh-card-cvv-data, bs-sip-toh-payments, bs-sip-toh-card-change-pin) → us-core-user |
| **Spring Security** | No existe en ningun MS (0/18) | Disponible per-MS segun necesidad |
| **API Security** | Solo Apigee (rate limit, API key) | Apigee + Spring Security (defense in depth) |

### 9.10 Observabilidad: Antes vs Despues

| Aspecto | AS-IS | TO-BE |
|---------|-------|-------|
| **Metricas** | Prometheus + Micrometer (variado, no todos) | Micrometer + Prometheus unificado (14/14 MS) |
| **Health checks** | Spring Actuator basico | Actuator + readiness/liveness probes detalladas |
| **Distributed tracing** | No implementado | OpenTelemetry + Zipkin/Jaeger (trace ID propagado) |
| **Log correlation** | Sin correlacion entre servicios | TraceId + SpanId en todos los logs (Sleuth/OTel) |
| **Endpoints de monitoreo** | `/actuator/health`, `/actuator/prometheus` (inconsistente) | Estandar: health, metrics, prometheus, info en todos |
| **Dashboard** | Metricas basicas por servicio | Per-endpoint metrics: latencia p50/p95/p99, error rate, throughput |

### 9.11 Impacto en Rendimiento (Estimacion)

```mermaid
graph LR
    subgraph latency ["Latencia por Request Type"]
        direction TB
        subgraph before_l ["ANTES"]
            B_R["Query simple<br/>(ej: GET config)<br/>~400-800ms"]
            B_W["Command<br/>(ej: POST payment)<br/>~800-2000ms"]
            B_E["EECC PDF<br/>~1000-3000ms"]
        end
        subgraph after_l ["DESPUES"]
            A_R["Query simple<br/>(cache hit)<br/>~50-100ms"]
            A_W["Command<br/>(ej: POST payment)<br/>~200-500ms"]
            A_E["EECC PDF<br/>~500-1500ms"]
        end
    end

    B_R -.->|"-75%"| A_R
    B_W -.->|"-60%"| A_W
    B_E -.->|"-50%"| A_E

    style B_R fill:#ff6b6b,stroke:#e03131,color:#fff
    style B_W fill:#ff6b6b,stroke:#e03131,color:#fff
    style B_E fill:#ff6b6b,stroke:#e03131,color:#fff
    style A_R fill:#51cf66,stroke:#2b8a3e,color:#fff
    style A_W fill:#51cf66,stroke:#2b8a3e,color:#fff
    style A_E fill:#51cf66,stroke:#2b8a3e,color:#fff
```

**Factores de mejora de rendimiento:**

| Factor | Reduccion estimada | Explicacion tecnica |
|--------|--------------------|---------------------|
| **Eliminacion de hops** | -40% latencia base | De 4 hops (UX→GW→Domain→FOH) a 2 hops (MS→Core). Cada hop agrega ~50-100ms (serialization + network + deserialization). |
| **Cache multi-nivel** | -60% para queries Producto | Caffeine L1 (in-process, ~1ms) evita round-trip a Redis (~5ms) y a Core (~50ms). TTL cortos mantienen freshness. |
| **Virtual Threads universales** | +3x throughput | De 200 threads (platform) a millones de virtual threads. Elimina thread starvation bajo I/O wait. |
| **Per-endpoint timeouts** | -95% worst-case timeout | De 100s/600s global a 3-15s per-endpoint. Fail-fast libera recursos rapidamente. |
| **Circuit breaker** | -80% cascading failures | Resilience4j abre circuito tras N failures. Evita que 1 core service caido bloquee todo el ecosistema. |
| **MongoDB vs MySQL** | +2x write throughput | Document model sin JOINs + replica set write concern w:1 + flexible schema. |

### 9.12 Resumen Ejecutivo de la Transformacion

```mermaid
mindmap
  root((Migracion<br/>AS-IS → TO-BE v3.3))
    Arquitectura
      4 capas → 4 capas nuevas (jn/pd/bs/product)
      18 MS → 14 MS
      CQRS fisico → Single MS
      4 hops → 2 hops
      Sin naming → {tipo}-sip-toh-{micro}
    Runtime
      Java 1.8+21 → Java 25 LTS
      SB 2.3+3.5 → SB 4.0
      39% VT → 100% VT + WebFlux (dispatcher)
      5 foundation libs → 2 libs
    Datos
      MySQL + sin DB → MongoDB 14 DBs
      3 Redis impl → Redis Cluster + Caffeine
      Sin outbox → Change Streams 50ms
      Sin idempotency → TTL 24h keys
    Resiliencia
      1/18 CB → 14/14 CB
      100s timeout → 3-15s tiers
      Sin retry → Exponential backoff
      Sin locks → Redis SETNX
    Endpoints
      ~120 endpoints → ~65 endpoints
      11 legacy v0 → 0 legacy
      73% en 2 MS → max 12% en 1 MS
      Sin convencion → /{tipo}-sip-toh-{micro}/v1/
    Nuevos MS
      jn-sip-toh-dispatcher (WebFlux)
      pd-sip-toh-campaigns (orquestador)
```

---

> **Documento generado como base de conocimiento para la propuesta de migracion v3.4 (18 -> 15 MS).**
> **Referencia:** `docs/architecture/migration-proposal-v3.md`
