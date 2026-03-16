# us-ux-cmd-toh-apigee — Command BFF Principal

> **Fecha:** 2026-03-10
> **Capa:** UX (BFF) | **Complejidad:** Muy Alta
> **Referencia:** [Guia Tecnica AS-IS](../../technical-guide-as-is.md) — Seccion 5.1.2

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-cmd-toh-apigee-private` |
| **groupId** | `pe.indigital.tunki.ux` |
| **Spring Boot** | 3.5.8 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Virtual Threads** | Si |
| **Circuit Breaker** | No |
| **Base Path** | `/c-toh/v1`, `/c-toh/v0` |
| **Foundation Lib** | `foundation-toh-spring-boot-httpclient` |
| **Exception Handler** | Modo UX |
| **Archivos Java** | 195 |
| **Controllers** | 16 |
| **Clases @Service** | 22 |

---

## 2. Proposito y Contexto de Negocio

Es el **BFF central de comandos** (escritura/mutacion) de toda la Tarjeta de Credito SIP. Concentra **TODAS** las operaciones que modifican estado:

- **Pagos** (OhPay, Ahorramas)
- **Cuotas** (creacion y simulacion de planes)
- **Bloqueo/Activacion** de tarjeta
- **Configuracion** de permisos
- **Credito Efectivo** (solicitud y simulacion)
- **Maxicash** (disposicion de efectivo)
- **Diferimiento** (aplazar deuda)
- **Aumento de linea** de credito
- **OTP** (generacion/validacion)
- **Login** SIP

**Este es el servicio con mayor acoplamiento funcional del ecosistema.** Concentra **11 de 15 features SIP (73%)**, lo cual es la **razon principal** de la migracion v3.

**Posicion en el User Journey:** Cada vez que el usuario realiza una accion transaccional en la app (pagar, bloquear, solicitar credito, etc.), el request pasa por este servicio. Es el punto critico de escritura de todo el ecosistema.

---

## 3. Arquitectura Interna

### 3.1 Estructura de Paquetes

```
pe.indigital.tunki.ux/
├── config/
│   ├── foundation/           # Configuracion base Foundation lib
│   ├── interceptor/          # HTTP interceptors (headers, logging)
│   ├── properties/           # Property mappings (@ConfigurationProperties)
│   └── web/                  # Web/servlet config
├── controller/
│   ├── parser/               # Request/response parsers compartidos
│   ├── v0/                   # 4 controllers LEGACY (passthrough sin transformacion)
│   │   ├── CardConfigRawController.java
│   │   ├── CardOperationRawController.java
│   │   ├── OtpRawController.java
│   │   └── PaymentRawController.java
│   └── v1/                   # 12 controllers ACTUALES
│       ├── BankAccountController.java
│       ├── CardConfigController.java
│       ├── CardOperationController.java
│       ├── CashAdvanceController.java
│       ├── CashCreditController.java
│       ├── CreditLineController.java
│       ├── DeferController.java
│       ├── InstallmentPlanController.java
│       ├── LoginController.java
│       ├── OTPController.java
│       ├── PaymentCreditCardController.java
│       └── SendingInformationController.java
├── domain/                   # 14 sub-dominios de negocio
│   ├── balance/
│   ├── banks/
│   ├── cards/
│   ├── cash_advance/
│   ├── cash_credit/
│   ├── credit_line/
│   ├── customerprofile/
│   ├── defer/
│   ├── enums/
│   ├── installment_plan/
│   ├── login/
│   ├── otp/
│   ├── payment/
│   ├── sending_information/
│   └── v0/                   # DTOs legacy
├── repositories/
│   ├── domian/               # ⚠️ Typo: deberia ser "domain"
│   │   ├── card_config/      # → us-core-customer
│   │   ├── core_customer/    # → us-core-customer
│   │   └── core_user/        # → us-core-user
│   └── impl/                 # Implementaciones de repos
├── services/
│   ├── impl/                 # 13 ServiceImpl classes
│   └── parser/               # Business parsers
└── utils/                    # Utilidades compartidas
```

### 3.2 Clases Clave

| Clase | Responsabilidad |
|-------|----------------|
| `PaymentCreditCardServiceImpl` | Orquesta pago OhPay/Ahorramas via Foundation → gw-cmd-toh |
| `CashCreditServiceImpl` | Solicitud y simulacion de credito efectivo |
| `CashAdvanceServiceImpl` | Disposicion de efectivo (Maxicash) |
| `InstallmentPlanServiceImpl` | Creacion y simulacion de planes de cuotas |
| `CardOperationServiceImpl` | Bloqueo/asociacion de tarjeta |
| `OTPServiceImpl` | Generacion/validacion de OTP (via us-component-cmd-otp) |
| `LoginServiceImpl` | Sign-in SIP (autenticacion del usuario en la TC) |
| `DeferServiceImpl` | Reprogramacion de deuda (aplazamiento) |
| `CreditLineServiceImpl` | Solicitud de aumento de linea de credito |

---

## 4. Diagrama de Flujo en el Ecosistema

```mermaid
graph TB
    APP["📱 App SIP"] --> APIGEE["🌐 Apigee"]
    APIGEE --> CMD["us-ux-cmd-toh-apigee<br/><b>16 controllers | 22 endpoints</b>"]

    subgraph features ["11 Features SIP concentradas (73%)"]
        direction LR
        F1["💳 Pagos<br/>#09 #10 #11"]
        F2["📋 Cuotas<br/>#12"]
        F3["🔒 Bloqueo<br/>#02"]
        F4["⚙️ Config<br/>#03"]
        F5["💰 Cash Credit<br/>#14"]
        F6["💵 Maxicash<br/>#15"]
        F7["📅 Defer<br/>#13"]
        F8["📈 Credit Line<br/>#16"]
        F9["🔑 OTP/Login<br/>#05"]
    end

    CMD --> FOUND["Foundation Lib<br/>(SipCardExecutor)"]
    FOUND --> GW_AUTH["us-gateway-auth-foh<br/>OAuth2 Token"]
    FOUND --> CORE_CUST["us-core-customer<br/>Datos cliente"]

    CMD --> GW_CMD["us-gateway-cmd-toh<br/>(100s timeout!)"]
    GW_CMD --> FOH["FOH API"]

    CMD --> GW_QRY["us-gateway-qry-toh<br/>(lecturas en comandos)"]
    CMD --> OTP_SVC["us-component-cmd-otp<br/>OTP Service"]
    CMD --> CORE_USER["us-core-user"]
    CMD --> CUST_PROF["us-ux-customer-profile"]

    style CMD fill:#ff6b6b,stroke:#e03131,color:#fff
    style features fill:#fff3e0,stroke:#ff922b
```

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant Apigee as 🌐 Apigee
    participant CMD as us-ux-cmd-toh
    participant Found as Foundation Lib
    participant GWAuth as gw-auth-foh
    participant Redis as Redis
    participant CoreCust as us-core-customer
    participant GWCmd as gw-cmd-toh
    participant FOH as FOH API

    Note over App,FOH: Flujo tipico: POST /c-toh/v1/payment/ohpay
    App->>Apigee: POST /c-toh/v1/payment/ohpay
    Apigee->>CMD: Forward (hop 1)

    CMD->>Found: SipCardExecutor.execute()
    Found->>Redis: GET foh_token
    alt Token expired
        Found->>GWAuth: POST /gateway/auth-foh (hop 2a)
        GWAuth->>FOH: OAuth2 client_credentials
        FOH-->>GWAuth: access_token
        Found->>Redis: SET foh_token TTL=250s
    end
    Found->>CoreCust: GET customer (hop 2b)
    CoreCust-->>Found: Customer data

    CMD->>GWCmd: POST /gateway/v1/ctoh/payment/ohpay (hop 3)
    Note over GWCmd: Timeout: 100s | Sin CB!
    GWCmd->>FOH: POST payment (hop 4)
    FOH-->>GWCmd: Response
    GWCmd-->>CMD: SIMPLE format
    CMD-->>App: UX format → 200 OK

    Note over App,FOH: Total: 4 hops | ~800ms-2s latencia
```

---

## 5. Endpoints REST

### 5.1 Endpoints v1 (`/c-toh/v1`) — 17 endpoints

| Metodo | Path | Controller | Feature SIP | Descripcion |
|--------|------|-----------|-------------|-------------|
| POST | `/payment/ohpay` | PaymentCreditCard | #09 | Pago con tarjeta debito OhPay |
| POST | `/payment/ahorramas` | PaymentCreditCard | #10 | Pago con AhorraMas |
| POST | `/{statementId}/send-pdf` | SendingInformation | #07 | Enviar EECC PDF por email |
| POST | `/otp` | OTP | #05 | Generar/validar OTP |
| POST | `/sign-in` | Login | #05 | Login SIP |
| POST | `/installment-plans` | InstallmentPlan | #12 | Crear plan de cuotas |
| POST | `/installment-plans/simulate` | InstallmentPlan | #12 | Simular plan de cuotas |
| POST | `/defer/reschedule` | Defer | #13 | Reprogramar deuda |
| POST | `/credit-line/increase` | CreditLine | #16 | Aumentar linea de credito |
| POST | `/cash-credit` | CashCredit | #14 | Solicitar credito efectivo |
| POST | `/cash-credit/simulation` | CashCredit | #14 | Simular credito efectivo |
| POST | `/cash-advance` | CashAdvance | #15 | Disposicion de efectivo |
| POST | `/cash-advance/simulation` | CashAdvance | #15 | Simular disposicion |
| POST | `/block-card` | CardOperation | #02 | Bloquear tarjeta |
| POST | `/associate-card` | CardOperation | #02 | Asociar tarjeta |
| POST | `/config` | CardConfig | #03 | Configurar tarjeta |
| POST | `/bank-account/validate` | BankAccount | #14 | Validar cuenta bancaria |

### 5.2 Endpoints v0 (`/c-toh/v0`) — 5 endpoints LEGACY

| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| POST | `/payment` | PaymentRaw | Pago raw (sin transformacion UX) |
| POST | `/otp` | OtpRaw | OTP raw |
| POST | `/block-card` | CardOperationRaw | Bloqueo raw |
| POST | `/associate-card` | CardOperationRaw | Asociacion raw |
| POST | `/config` | CardConfigRaw | Config raw |

> **Total: 22 endpoints** (17 v1 + 5 v0 legacy)

---

## 6. Dependencias Maven

| Dependencia | Proposito |
|-------------|-----------|
| `foundation-toh-spring-boot-httpclient` | HTTP client con sesion FOH automatica (SipCardExecutor) |
| `exception-handler` | Manejo estandar de errores (modo UX) |
| `tunki-encrypt-util` | Encriptacion AES/RSA |
| `tunki-common` | Utilidades compartidas |
| `spring-boot-starter-web` | REST API |
| `spring-boot-starter-actuator` | Health + Prometheus |
| `micrometer-registry-prometheus` | Metricas |

---

## 7. Integraciones

| Servicio Destino | URL (dev) | Timeout | Proposito |
|-----------------|-----------|---------|-----------|
| `us-gateway-cmd-toh-apigee-private` | :8080 | 100s | Proxy de comandos → FOH |
| `us-gateway-qry-toh-apigee-private` | :8080 | 100s | Lecturas dentro de comandos |
| `us-gateway-foh-service` | :8080 | 100s | Gateway FOH legacy |
| `us-gateway-auth-foh` | :8080 | 100s | Autenticacion OAuth2 |
| `us-core-customer-service` | :8080 | 100s | Datos del cliente |
| `us-core-user-service` | :8080 | 100s | Datos de usuario |
| `us-ux-customer-profile` | :8080 | 100s | Perfil del cliente |
| `us-component-cmd-otp` | :8080 | 100s | Servicio OTP |

**Upstream (quien llama a este servicio):**
- Apigee API Gateway (unico punto de entrada)

---

## 8. Configuracion

```yaml
# application.yml - Configuracion relevante
spring:
  threads:
    virtual:
      enabled: true            # Virtual Threads habilitados

foundation:
  redis:
    ttl: 250                   # Cache de token FOH en segundos
  httpclient:
    ttl: 5                     # HTTP client TTL (Foundation) en segundos

# Configuracion de negocio
app:
  fr-bypass: true              # Facial Recognition 2.0 bypassed
  time-restriction: "08:00-23:00"  # Horario de operacion
  ohpay-code: 2
  ahorramas-code: 1
  cash-credit-validation: enabled

exception-handler:
  response-type: UX            # Formato de respuesta para frontend
```

---

## 9. Patrones y Librerias

### 9.1 Foundation Lib + SipCardExecutor
Todos los endpoints que interactuan con FOH usan el patron SipCardExecutor:
1. Obtiene token OAuth2 via `us-gateway-auth-foh` (cacheado en Redis TTL 250s)
2. Resuelve customer via `us-core-customer`
3. Ejecuta la operacion con la sesion FOH activa

### 9.2 Exception Handler (Modo UX)
Respuestas formateadas para frontend con mensaje sanitizado y estructura estandar.

### 9.3 Controller v0 vs v1
- **v0:** Passthrough directo al gateway sin transformacion de datos (legacy)
- **v1:** Transformacion completa de request/response con parsers dedicados

### 9.4 Parser Pattern
Cada servicio tiene parsers dedicados en `services/parser/` para transformar DTOs entre capas.

---

## 10. Mapeo a Migracion v3

### 10.1 Fragmentacion en 9 Microservicios

Este servicio es el que mas impacto recibe en la migracion v3. Se fragmenta en **9 MS independientes**:

```mermaid
graph TB
    CMD["us-ux-cmd-toh-apigee<br/><b>22 endpoints | 11 features</b>"]

    subgraph producto ["🟠 Producto (2 MS)"]
        P1["ux-card-config<br/>POST /config → 1 ep"]
        P2["ux-card-data<br/>POST /otp, /sign-in → 2 ep"]
    end

    subgraph negocio ["🔵 Negocio (3 MS)"]
        B1["ux-payments<br/>POST /payment/* → 2 ep"]
        B2["ux-installments<br/>POST /installment-plans/* → 2 ep"]
        B3["ux-activation<br/>POST /block-card, /associate-card → 2 ep"]
    end

    subgraph subproducto ["🟣 Sub-Producto (4 MS)"]
        S1["ux-cash-credit<br/>POST /cash-credit/*, /bank-account → 3 ep"]
        S2["ux-maxicash<br/>POST /cash-advance/* → 2 ep"]
        S3["ux-defer<br/>POST /defer/reschedule → 1 ep"]
        S4["ux-credit-line<br/>POST /credit-line/increase → 1 ep"]
    end

    CMD -->|"config"| P1
    CMD -->|"otp, login"| P2
    CMD -->|"pagos"| B1
    CMD -->|"cuotas"| B2
    CMD -->|"bloqueo"| B3
    CMD -->|"cash-credit"| S1
    CMD -->|"maxicash"| S2
    CMD -->|"defer"| S3
    CMD -->|"credit-line"| S4

    style CMD fill:#ff6b6b,stroke:#e03131,color:#fff
    style P1 fill:#ff922b,stroke:#e8590c,color:#fff
    style P2 fill:#ff922b,stroke:#e8590c,color:#fff
    style B1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B3 fill:#339af0,stroke:#1c7ed6,color:#fff
    style S1 fill:#b197fc,stroke:#7950f2,color:#fff
    style S2 fill:#b197fc,stroke:#7950f2,color:#fff
    style S3 fill:#b197fc,stroke:#7950f2,color:#fff
    style S4 fill:#b197fc,stroke:#7950f2,color:#fff
```

### 10.2 Tabla de Migracion por Endpoint

| Endpoint AS-IS | Feature | MS TO-BE v3 | Cambios |
|----------------|---------|-------------|---------|
| POST `/payment/ohpay` | #09 | `bs-sip-toh-payments` | + Idempotency + Distributed Lock |
| POST `/payment/ahorramas` | #10 | `bs-sip-toh-payments` | + Idempotency + Distributed Lock |
| POST `/otp` | #05 | `bs-sip-toh-card-cvv-data` | OTP directo a us-core-user |
| POST `/sign-in` | #05 | `bs-sip-toh-card-cvv-data` | Login embebido |
| POST `/installment-plans` | #12 | `bs-sip-toh-installments` | + Idempotency |
| POST `/installment-plans/simulate` | #12 | `bs-sip-toh-installments` | Sin cambios |
| POST `/defer/reschedule` | #13 | `product-sip-toh-defer` | + Idempotency |
| POST `/credit-line/increase` | #16 | `product-sip-toh-credit-line` | + Idempotency |
| POST `/cash-credit` | #14 | `product-sip-toh-cash-credit` | + Idempotency + Outbox |
| POST `/cash-credit/simulation` | #14 | `product-sip-toh-cash-credit` | Sin cambios |
| POST `/cash-advance` | #15 | `product-sip-toh-cash-advance` | + Idempotency + Outbox |
| POST `/cash-advance/simulation` | #15 | `product-sip-toh-cash-advance` | Sin cambios |
| POST `/block-card` | #02 | `bs-sip-toh-activation` | + Notification directa |
| POST `/associate-card` | #02 | `bs-sip-toh-activation` | + Notification directa |
| POST `/config` | #03 | `bs-sip-toh-card-config` | Sin OTP, sin encryption |
| POST `/bank-account/validate` | #14 | `product-sip-toh-cash-credit` | Validacion embebida |
| POST `/{id}/send-pdf` | #07 | `pd-sip-toh-eecc` | Move to EECC context |
| 5 endpoints v0 | Legacy | **ELIMINADOS** | Migrados a v1 antes de eliminar |

### 10.3 Que se Elimina
- **5 endpoints v0** legacy (passthrough sin transformacion)
- **Capa Gateway** (us-gateway-cmd-toh): cada MS v3 integra directo con core services
- **Foundation auth round-trip**: cada MS maneja auth internamente

---

## 11. Deuda Tecnica y Observaciones

| # | Hallazgo | Severidad | Impacto |
|---|----------|-----------|---------|
| 1 | **73% feature concentration** (11/15 SIP) | Critica | Monolito distribuido — un deploy afecta 11 features |
| 2 | **Sin idempotencia** en endpoints de pago | Critica | Pagos duplicados posibles si retry |
| 3 | **Sin distributed lock** | Alta | Race conditions en operaciones concurrentes |
| 4 | **Sin circuit breaker** | Alta | Cascading failures si gw-cmd-toh o FOH caen |
| 5 | **Timeouts 100s uniformes** | Alta | Thread blocking hasta 100s sin proteccion |
| 6 | **11 endpoints v0 legacy** | Media | Duplicacion de logica, sin transformacion UX |
| 7 | **Typo en package** `repositories/domian/` | Baja | Inconsistencia de naming |
| 8 | **FR bypass hardcodeado** | Media | Feature flag en config, no dinamico |

**Metricas de complejidad:**

| Metrica | Valor | Evaluacion |
|---------|-------|------------|
| Controllers | 16 (4 v0 + 12 v1) | Muy Alta |
| Clases @Service | 22 | Muy Alta |
| Endpoints totales | 22 | Muy Alta |
| Domain sub-packages | 14 | Muy Alta |
| Repository implementations | 9+ | Alta |
| Integraciones directas | 8 servicios | Alta |

---

## 12. Referencias

| Documento | Enlace |
|-----------|--------|
| Guia Tecnica AS-IS | [technical-guide-as-is.md](../../technical-guide-as-is.md) — Seccion 5.1.2 |
| Propuesta Migracion v3 | [migration-proposal-v3.md](../../migration-proposal-v3.md) |
| Gateway Command (downstream) | [us-gateway-cmd-toh.md](../gateway/us-gateway-cmd-toh.md) |
| Gateway Auth (transversal) | [us-gateway-auth-foh.md](../gateway/us-gateway-auth-foh.md) |
| Payment Domain (downstream) | [us-domain-payment-toh.md](../domain/us-domain-payment-toh.md) |
| Query BFF (contraparte CQRS) | [us-ux-qry-toh-apigee.md](us-ux-qry-toh-apigee.md) |
