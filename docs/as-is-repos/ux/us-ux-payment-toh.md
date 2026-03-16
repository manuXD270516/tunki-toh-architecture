# us-ux-payment-toh -- Documento Tecnico

> **Generado:** 2026-03-09 | **Fuente:** Codigo fuente + technical-guide-as-is.md
> **Estado:** AS-IS (pre-migracion v3)

---

## 1. Identidad del Microservicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-payment-toh` |
| **groupId** | `pe.indigital.tunki` |
| **Version** | `1.0.0` |
| **Spring Boot** | 3.5.3 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Path** | `/payment/toh/v2` |
| **Virtual Threads** | No habilitado |
| **Circuit Breaker** | No implementado |
| **Spring Security** | No (seguridad delegada a Apigee) |
| **Base Package** | `pe.indigital.tunki.payment` |
| **Clase Main** | `UsUxPaymentTohApplication` |

**Repositorio Maven:** Azure DevOps Artifacts (`BackendArtifactsInDigitalpePro@Local`)

**Plugins de Build:**
- `spring-boot-maven-plugin` -- empaquetado ejecutable
- `jacoco-maven-plugin` (0.8.10) -- cobertura de codigo (excluye Properties, redis, dto, Test)

---

## 2. Proposito y Contexto de Negocio

### 2.1 Funcion Principal

`us-ux-payment-toh` es el **BFF (Backend for Frontend) de pagos** de la tarjeta de credito SIP -- Tarjeta OH. Gestiona el flujo mas critico del sistema financiero: el **pago de la tarjeta de credito** desde la aplicacion movil.

### 2.2 Features SIP que Cubre

| Feature SIP | Descripcion | Fuente de Pago |
|-------------|-------------|----------------|
| **#09** | Pago con OhPay | Tarjeta Debito SIP interna |
| **#10** | Pago con AhorraMas | Cuenta AhorraMas (ahorro interno) |
| **#11** | Pago con Debito externo | Tarjeta de debito de otra entidad |

### 2.3 Flujo de Negocio del Usuario

1. El usuario navega desde la vista de producto (`pd-sip-toh-home`) haciendo tap en **"Pagar Tarjeta"**
2. **Ver detalle de deuda:** Consulta montos pendientes, fechas de facturacion, ITF
3. **Seleccionar fuente de fondos:** OhPay, AhorraMas o debito externo
4. **Validar (next-step):** Validacion multi-paso antes de ejecutar el pago
5. **Ejecutar pago:** Procesamiento de la transaccion financiera
6. **Constancia de pago:** Respuesta con numero de operacion y datos del titular

### 2.4 Naturaleza Transaccional

Este es un servicio **write-heavy y transaccional** -- a diferencia de los servicios de consulta (read-heavy). Cada operacion de pago modifica saldos en cuentas reales. En la migracion v3, esto requiere **idempotency key** y **distributed lock** para evitar pagos duplicados.

### 2.5 Mapeo v3

En la arquitectura v3 (migration-proposal-v3.md), este servicio migra a **`bs-sip-toh-payments`** dentro de la capa de **Negocio**. `bs-sip-toh-payments` absorbe tanto este servicio UX como su domain correspondiente (`us-domain-payment-toh`), integrando directamente con los core services (`us-bs-ahorramas`, `us-bs-ohpay`, `us-core-account`).

---

## 3. Arquitectura Interna

### 3.1 Arbol de Paquetes

```
pe.indigital.tunki.payment
|-- UsUxPaymentTohApplication.java              # @SpringBootApplication
|
|-- config/
|   |-- foundation/
|   |   +-- FoundationConfig.java               # @Configuration - SipCardExecutor, Redis, Auth
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java        # HandlerInterceptor + OkHttp Interceptor
|   |   +-- RequestHeadersEnum.java              # Enum de 13 headers (X-Auth-FOH, X-User-Id, etc.)
|   +-- web/
|       |-- ApplicationConfig.java               # PropertySourcesPlaceholderConfigurer
|       |-- CustomJsonSerializable.java           # @JsonComponent - deserializadores estrictos
|       +-- WebConfig.java                        # WebMvcConfigurer - registra interceptor
|
|-- controller/
|   |-- PaymentController.java                   # @RestController - 6 endpoints de pago
|   |-- PaymentValidationController.java          # @RestController - 1 endpoint validacion
|   |-- request/
|   |   |-- NextStepRequest.java                  # DTO: amount, paymentType, paymentTypeCode, token
|   |   |-- PayCreditCardRequest.java             # DTO: paymentTypeCode, amount
|   |   +-- PaymentDebitRequest.java              # DTO: amount, paymentTypeCode
|   +-- response/
|       |-- AmountDataResponse.java               # DTO respuesta
|       |-- NextStepResponse.java                 # DTO: requiresRedirect, nextUrl
|       |-- PayCreditCardResponse.java            # DTO: transactionNumber, detail, amount, etc.
|       |-- PaymentDataResponse.java              # DTO respuesta
|       |-- PaymentDebitConfirmationResponse.java  # DTO: orderStatus, operationNumber, etc.
|       +-- PaymentDetailResponse.java            # DTO: termsAndConditions, amounts, payments
|
|-- domain/
|   |-- command/
|   |   |-- PayCreditCardCommand.java             # Command: paymentTypeCode, amount
|   |   +-- PaymentDebitCommand.java              # Command: amount, paymentTypeCode
|   +-- model/
|       |-- AmountData.java                        # Modelo de montos
|       |-- NextStep.java                          # Modelo: requiresRedirect, nextUrl
|       |-- PayCreditCard.java                     # Modelo: transactionNumber, detail, amount, name
|       |-- PaymentData.java                       # Modelo de datos de pago
|       |-- PaymentDebit.java                      # Modelo: orderNumber, transactionId, personData
|       |-- PaymentDebitConfirmation.java           # Modelo: orderStatus, operationNumber, etc.
|       +-- PaymentDetail.java                     # Modelo: billing dates, amounts, ITF
|
|-- mapper/
|   |-- NextStepMapper.java                        # NextStep -> NextStepResponse
|   |-- PayCreditCardCommandMapper.java            # PayCreditCardRequest -> PayCreditCardCommand
|   |-- PayCreditCardMapper.java                   # PayCreditCard -> PayCreditCardResponse
|   |-- PaymentDebitCommandMapper.java             # PaymentDebitRequest -> PaymentDebitCommand
|   |-- PaymentDebitConfirmationMapper.java        # PaymentDebitConfirmation -> Response
|   |-- PaymentDebitMapper.java                    # PaymentDebit -> PaymentDebitResponse
|   +-- PaymentDetailMapper.java                   # PaymentDetail -> PaymentDetailResponse
|
|-- repository/
|   |-- PaymentRepository.java                     # Interface (6 metodos)
|   |-- PaymentValidationRepository.java           # Interface (1 metodo)
|   |-- domain/
|   |   |-- AmountFohData.java                     # DTO FOH de montos
|   |   |-- PaymentDebitResponse.java              # DTO respuesta FOH debito
|   |   |-- PaymentDetailFohResponse.java          # DTO respuesta FOH detalle
|   |   |-- PaymentFohData.java                    # DTO FOH datos de pago
|   |   +-- PaymentMethodResponse.java             # DTO metodos de pago (inner class PaymentMethod)
|   +-- impl/
|       |-- PaymentRepositoryImpl.java             # @Repository - 6 llamadas via SipCardExecutor
|       +-- PaymentValidationRepositoryImpl.java   # @Repository - 1 llamada via SipCardExecutor
|
|-- service/
|   |-- PaymentService.java                        # Interface (6 metodos)
|   |-- PaymentValidationService.java              # Interface (1 metodo)
|   |-- impl/
|   |   |-- PaymentServiceImpl.java                # @Service - logica de pagos + error handling
|   |   +-- PaymentValidationServiceImpl.java      # @Service - validacion con token CIAM
|   +-- parser/
|       +-- PaymentParser.java                     # @Component - transforma FOH Response -> Domain Model
|
+-- utils/
    |-- BuildRequest.java                          # @Service - construye SipCardHttpRequest
    |-- Constants.java                             # Constantes: headers, deeplink, mensajes error
    +-- RequestContextUtil.java                    # Utilidad: obtiene HttpServletRequest actual
```

### 3.2 Conteo de Clases

| Tipo | Cantidad | Clases |
|------|----------|--------|
| **Controllers** | 2 | PaymentController, PaymentValidationController |
| **Services** | 2+1 | PaymentServiceImpl, PaymentValidationServiceImpl, BuildRequest |
| **Repositories** | 2 | PaymentRepositoryImpl, PaymentValidationRepositoryImpl |
| **Mappers** | 7 | Request-to-Command, Model-to-Response (manuales, sin MapStruct) |
| **DTOs Request** | 3 | PayCreditCardRequest, PaymentDebitRequest, NextStepRequest |
| **DTOs Response** | 6 | PaymentDetailResponse, PayCreditCardResponse, etc. |
| **Commands** | 2 | PayCreditCardCommand, PaymentDebitCommand |
| **Domain Models** | 7 | PaymentDetail, PayCreditCard, NextStep, PaymentDebit, etc. |
| **Repository Domain** | 5 | PaymentDetailFohResponse, PaymentMethodResponse, etc. |
| **Config** | 5 | FoundationConfig, WebConfig, ApplicationConfig, etc. |
| **Utils** | 3 | BuildRequest, Constants, RequestContextUtil |
| **Total** | **51** | |

### 3.3 Capas de la Arquitectura Interna

```
Controller Layer       Request DTOs ──> Command Mappers ──> Commands
        |                                                      |
        v                                                      v
Service Layer          PaymentServiceImpl (logica + error handling)
        |                     |
        |              PaymentParser (transformacion FOH -> Domain)
        v                     |
Repository Layer       SipCardExecutor ──> HTTP a domain-payment-toh
        |
        v
Foundation Layer       Redis (auth cache) + Auth FOH + Core Customer
```

---

## 4. Diagrama de Flujo

### 4.1 Flujo Completo de Pago (Secuencia)

```mermaid
sequenceDiagram
    autonumber
    participant App as App Movil
    participant UXPay as us-ux-payment-toh
    participant DmPay as us-domain-payment-toh
    participant FOH as FOH API / Core Services

    Note over App, FOH: Fase 1 -- Consultar Detalle de Deuda
    App->>UXPay: GET /payment/toh/v2/details
    UXPay->>DmPay: GET /domain/payment/toh/v2/details
    DmPay->>FOH: Consultar deuda (us-core-account)
    FOH-->>DmPay: Deuda actual + montos + fechas
    DmPay-->>UXPay: PaymentDetailFohResponse
    Note over UXPay: PaymentParser transforma<br/>FOH Response -> Domain Model
    UXPay-->>App: PaymentDetailResponse (montos, ITF, fechas)

    Note over App, FOH: Fase 2 -- Listar Fuentes de Pago
    App->>UXPay: GET /payment/toh/v2/accounts
    UXPay->>DmPay: GET /domain/payment/toh/v2/accounts
    DmPay->>FOH: Consultar cuentas disponibles
    FOH-->>DmPay: Lista de metodos de pago
    DmPay-->>UXPay: PaymentMethodResponse
    UXPay-->>App: Metodos: OhPay, AhorraMas, Debito externo

    Note over App, FOH: Fase 3 -- Validacion Multi-Paso (next-step)
    App->>UXPay: POST /payment/toh/v2/validation/next-step
    Note over UXPay: Valida token x-authorization-ciam
    UXPay->>DmPay: POST /domain/payment/toh/v2/validation/next-step
    DmPay->>FOH: Validar pago (monto, tipo, reglas negocio)
    FOH-->>DmPay: Validacion OK / Requiere redireccion
    DmPay-->>UXPay: NextStep {requiresRedirect, nextUrl}
    UXPay-->>App: Continuar o redirigir

    Note over App, FOH: Fase 4 -- Ejecutar Pago (ejemplo: OhPay)
    App->>UXPay: POST /payment/toh/v2/ohpay
    Note over UXPay: PayCreditCardCommandMapper<br/>Request -> Command
    UXPay->>DmPay: POST /domain/payment/toh/v2/ohpay
    DmPay->>FOH: Ejecutar pago (us-bs-ohpay)
    FOH-->>DmPay: Transaccion exitosa
    DmPay-->>UXPay: PayCreditCard
    UXPay-->>App: Constancia: transactionNumber, amount, name
```

### 4.2 Flujo de Pago con Debito Externo

```mermaid
sequenceDiagram
    autonumber
    participant App as App Movil
    participant UXPay as us-ux-payment-toh
    participant DmPay as us-domain-payment-toh
    participant Ext as Pasarela Externa

    App->>UXPay: POST /payment/toh/v2/debit/billing
    Note over UXPay: PaymentDebitCommandMapper<br/>Request -> Command
    UXPay->>DmPay: POST /domain/payment/toh/v2/debit/billing
    DmPay->>Ext: Generar orden de pago
    Ext-->>DmPay: orderNumber + token + personData
    DmPay-->>UXPay: PaymentDebit
    UXPay-->>App: Redirigir a pasarela con orderNumber

    Note over App: Usuario completa pago en pasarela
    App->>UXPay: GET /payment/toh/v2/debit/confirmation/{orderNumber}
    UXPay->>DmPay: GET /domain/payment/toh/v2/debit/confirmation/{orderNumber}
    DmPay->>Ext: Consultar estado de orden
    Ext-->>DmPay: Estado: aprobado/rechazado
    DmPay-->>UXPay: PaymentDebitConfirmation
    UXPay-->>App: Constancia: orderStatus, operationNumber, paidAmount
```

### 4.3 Flujo de Error en Pago

```mermaid
flowchart TD
    A[POST /ohpay o /ahorramas] --> B{SipCardExecutor.execute}
    B -->|Exito| C[PayCreditCard Response]
    B -->|HttpClientException| D{HTTP Code?}
    D -->|422 Unprocessable| E[Mensaje del backend]
    D -->|Otro codigo| F["Algo inesperado ocurrio..."]
    E --> G[BusinessException con HOME_BUTTON deeplink]
    F --> G
    G --> H[exception-handler UX mode]
    H --> I[Respuesta formateada para App]
```

---

## 5. Endpoints REST

### 5.1 PaymentController (`/payment/toh/v2`)

| # | Metodo | Path | Descripcion | Request Body | Response |
|---|--------|------|-------------|-------------|----------|
| 1 | `GET` | `/details` | Detalle de deuda de la tarjeta | -- (query param: `paymentType` opcional) | `PaymentDetailResponse` |
| 2 | `POST` | `/ohpay` | Pagar con tarjeta debito OhPay | `PayCreditCardRequest` {paymentTypeCode, amount} | `PayCreditCardResponse` |
| 3 | `POST` | `/ahorramas` | Pagar con cuenta AhorraMas | `PayCreditCardRequest` {paymentTypeCode, amount} | `PayCreditCardResponse` |
| 4 | `GET` | `/accounts` | Listar cuentas/metodos de pago | -- | `PaymentMethodResponse` |
| 5 | `POST` | `/debit/billing` | Generar informacion de debito | `PaymentDebitRequest` {amount, paymentTypeCode} | `PaymentDebitResponse` |
| 6 | `GET` | `/debit/confirmation/{orderNumber}` | Confirmar pago debito externo | -- (path variable: orderNumber) | `PaymentDebitConfirmationResponse` |

### 5.2 PaymentValidationController (`/payment/toh/v2/validation`)

| # | Metodo | Path | Descripcion | Request Body | Response |
|---|--------|------|-------------|-------------|----------|
| 7 | `POST` | `/next-step` | Validacion multi-paso pre-pago | `NextStepRequest` {amount, paymentType, paymentTypeCode} | `NextStepResponse` |

**Nota sobre headers requeridos:**
- Todos los endpoints requieren los headers de la Foundation lib (propagados via `RequestHeaderInterceptor`)
- El endpoint `/next-step` requiere adicionalmente el header `x-authorization-ciam` (token CIAM)
- El header `X-Auth-FOH` es **obligatorio** en todos los requests -- su ausencia lanza `IllegalArgumentException`

### 5.3 DTOs de Request

**PayCreditCardRequest** (usado por `/ohpay` y `/ahorramas`):
```java
{
    "paymentTypeCode": Integer,  // Codigo del tipo de pago
    "amount": Double             // Monto a pagar
}
```

**PaymentDebitRequest** (usado por `/debit/billing`):
```java
{
    "amount": Double,            // Monto a pagar
    "paymentTypeCode": Integer   // Codigo del tipo de pago
}
```

**NextStepRequest** (usado por `/validation/next-step`):
```java
{
    "amount": Double,            // @NotNull - Monto a validar
    "paymentType": String,       // @NotNull - Tipo de pago (texto)
    "paymentTypeCode": Integer   // @NotNull - Codigo tipo de pago
    // token: inyectado desde header x-authorization-ciam
}
```

### 5.4 Modelos de Respuesta Clave

**PaymentDetail** (respuesta de `/details`):
- `termsAndConditions`: Boolean -- si se aceptaron T&C
- `billingStartDate`, `billingClosingDate`, `lastPaymentDate`: fechas de facturacion
- `maximumLimitAmount`, `minimumLimitAmount`: limites de pago
- `itf`, `itfMinimum`: Impuesto a las Transacciones Financieras
- `hasPaymentInProgress`, `hasTotalPaymentInProgress`: banderas de pago en curso
- `amounts[]`: lista de montos por tipo de pago (codigo, descripcion, monto, habilitado)
- `payments[]`: historial de pagos (numero, monto, tipo, fecha)

**PayCreditCard** (respuesta de `/ohpay` y `/ahorramas`):
- `transactionNumber`: numero de operacion
- `transactionDate`, `transactionAmount`: fecha y monto
- `name`, `documentNumber`, `email`: datos del titular

**PaymentDebitConfirmation** (respuesta de `/debit/confirmation`):
- `orderStatus`: estado de la orden (aprobado/rechazado)
- `operationNumber`: numero de operacion bancaria
- `date`, `time`: fecha y hora de la operacion
- `paidAmount`: monto pagado
- `debitCard`: tarjeta de debito usada

---

## 6. Dependencias Maven

### 6.1 Dependencias Spring Boot

| Dependencia | Proposito |
|-------------|-----------|
| `spring-boot-starter-web` | Servidor web embebido (Tomcat) |
| `spring-boot-starter-validation` | Validacion Jakarta (`@NotNull`, `@Valid`) |
| `spring-boot-starter-actuator` | Health checks y metricas |
| `spring-boot-starter-test` | Testing (scope test) |

### 6.2 Librerias Internas (InDigital)

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `foundation-toh-spring-boot-httpclient` | 3.18.9 | **SipCardExecutor** - HTTP client con sesion FOH automatica |
| `exception-handler` | 3.18.9 | Manejo global de excepciones (modo UX) |
| `tunki-common` | 1.5.0 | Utilidades comunes Tunki |

### 6.3 Librerias Terceros

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `lombok` | 1.18.30 | Generacion de boilerplate (getters, builders, etc.) |

### 6.4 Dependencias Transitivas Notables

Via `foundation-toh-spring-boot-httpclient`:
- **OkHttp** -- cliente HTTP (evidenciado por `Interceptor`, `Request`, `Response` en `RequestHeaderInterceptor`)
- **Jedis** -- cliente Redis para cache de token FOH
- **Jackson** -- serializacion JSON (reforzada con `CustomJsonSerializable`)

---

## 7. Integraciones

### 7.1 Mapa de Integraciones

```
                                    +------------------------+
                                    | us-core-customer       |
                                    | (Foundation auto-call) |
                                    +------------------------+
                                              ^
                                              | Resolver customer ID
                                              |
+----------+    HTTP     +-------------------+    HTTP     +---------------------+
| App      | ---------> | us-ux-payment-toh | ---------> | us-domain-payment   |
| Movil    | <--------- | (este servicio)   | <--------- | -toh                |
+----------+             +-------------------+             +---------------------+
                            |            ^                          |
                            |            |                          v
                            v            |                 +------------------+
                    +--------------+     |                 | FOH API /        |
                    | Redis        |     |                 | Core Services    |
                    | (auth cache) |     |                 | (us-bs-ohpay,    |
                    +--------------+     |                 | us-bs-ahorramas, |
                                         |                 | us-core-account) |
                                 +------------------+      +------------------+
                                 | us-gateway-auth  |
                                 | -foh             |
                                 | (token OAuth2)   |
                                 +------------------+
```

### 7.2 Detalle de Integraciones

| Servicio Destino | URL Base (dev) | Protocolo | Via |
|------------------|----------------|-----------|-----|
| `us-domain-payment-toh` | `http://us-domain-payment-toh-service:8080` | HTTP (SipCardExecutor) | Directa |
| `us-core-customer` | `http://us-core-customer-service:8080` | HTTP (Foundation) | Automatica |
| `us-gateway-auth-foh` | `http://us-gateway-auth-foh-service:8080` | HTTP (Foundation) | Automatica |
| **Redis** | `localhost:6379` (dev) | Jedis | Foundation lib |

### 7.3 Rutas al Domain Service

Todas las llamadas HTTP al domain pasan por `PaymentRepositoryImpl` y `PaymentValidationRepositoryImpl` usando `SipCardExecutor`:

| Operacion UX | Metodo | Ruta Domain |
|--------------|--------|-------------|
| getPaymentDetail | GET | `/domain/payment/toh/v2/details` |
| payWithAhorramas | POST | `/domain/payment/toh/v2/ahorramas` |
| payWithOhPay | POST | `/domain/payment/toh/v2/ohpay` |
| getAccounts | GET | `/domain/payment/toh/v2/accounts` |
| generateDebitBilling | POST | `/domain/payment/toh/v2/debit/billing` |
| getDebitConfirmation | GET | `/domain/payment/toh/v2/debit/confirmation/{orderNumber}` |
| getNextStep | POST | `/domain/payment/toh/v2/validation/next-step` |

### 7.4 Timeouts

| Componente | Configuracion | Valor |
|------------|---------------|-------|
| Foundation HTTP Client TTL | `foundation.httpclient.ttl` | **5 segundos** |
| Redis TTL (token FOH cache) | `foundation.redis.ttl` | **250 segundos** |

> **Nota:** El HTTP Client TTL de 5s se aplica globalmente a todas las llamadas via SipCardExecutor. No existe configuracion per-endpoint. En v3 se implementara `@EndpointTimeout` con 4 tiers (3s/5s/10s/15s).

---

## 8. Configuracion

### 8.1 application.properties (Base)

```properties
# Identidad
appName=us-ux-payment-toh
spring.application.name=us-ux-payment-toh

# Deployment (variables de entorno)
environment=${APP_ENVIRONMENT}
image.tag=${AZURE_DEVOPS_BUILD_VERSION:0}
server.port=${APP_PORT:8080}
spring.profiles.active=${APP_ENVIRONMENT}
version=release-${APP_RELEASE:0}

# Exception Handler -- modo UX (respuesta formateada para frontend)
toh.exception-handler.response-type=UX

# Foundation Library
foundation.services-api.core-customer=${CORE_CUSTOMER:http://us-core-customer-service:8080}
foundation.services-api.gateway-auth=${GATEWAY_AUTH:http://us-gateway-auth-foh-service:8080}
foundation.redis.host=${REDIS_HOST:localhost}
foundation.redis.port=${REDIS_PORT:6379}
foundation.redis.ttl=${TTL_TOKEN_FOH:250}
foundation.httpclient.ttl=${HTTP_CLIENT_TTL:5}

# Actuator
management.endpoints.web.exposure.include=health, info, metrics

# Logging
logging.level.ROOT=INFO
```

### 8.2 application-dev.properties

```properties
# Integracion con domain service
services-api.domain-payment-toh.base-url=http://us-domain-payment-toh-service:8080
```

### 8.3 Perfiles Disponibles

| Perfil | Archivo | Proposito |
|--------|---------|-----------|
| `dev` | `application-dev.properties` | Desarrollo / Kubernetes local |
| `qa` | `application-qa.properties` | QA / Testing |
| `uat` | `application-uat.properties` | User Acceptance Testing |
| `prod` | `application-prod.properties` | Produccion |

### 8.4 Variables de Entorno Requeridas

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `APP_ENVIRONMENT` | -- (requerido) | Perfil activo: dev/qa/uat/prod |
| `APP_PORT` | 8080 | Puerto del servidor |
| `CORE_CUSTOMER` | `http://us-core-customer-service:8080` | URL core-customer |
| `GATEWAY_AUTH` | `http://us-gateway-auth-foh-service:8080` | URL gateway-auth |
| `REDIS_HOST` | `localhost` | Host Redis |
| `REDIS_PORT` | 6379 | Puerto Redis |
| `TTL_TOKEN_FOH` | 250 | TTL cache token FOH (segundos) |
| `HTTP_CLIENT_TTL` | 5 | Timeout HTTP client (segundos) |
| `APP_RELEASE` | 0 | Version de release |
| `AZURE_DEVOPS_BUILD_VERSION` | 0 | Version de build |

### 8.5 Configuracion de Redis

Configurada en `FoundationConfig.java`:
- **Max Total Connections:** 8 (pool fijo)
- **Host/Port:** Inyectados via properties
- **Proposito unico:** Cache de token OAuth2 de `us-gateway-auth-foh` (TTL: 250s)
- **Implementacion:** Jedis (via Foundation lib, no Spring Data Redis)

---

## 9. Patrones de Diseno y Arquitectura

### 9.1 Foundation Library + SipCardExecutor

El patron central del servicio. `SipCardExecutor` encapsula:

1. **Auto-autenticacion FOH:** Antes de cada request HTTP al domain, obtiene (o reutiliza del cache Redis) un token OAuth2 de `us-gateway-auth-foh`
2. **Customer resolution:** Resuelve el `customerId` via `us-core-customer-service` a partir del `userId` del header
3. **Request building:** `BuildRequest` construye `SipCardHttpRequest` con la URL base del domain, path, metodo, body, query params y headers adicionales
4. **HTTP execution:** Realiza la llamada HTTP via `HttpExecutor` (basado en OkHttp)

```java
// Flujo interno de SipCardExecutor (simplificado):
// 1. SessionService.getSession(userId)  -> obtiene/cachea token FOH
// 2. CustomerRepository.getCustomer()   -> resuelve customer ID
// 3. HttpExecutor.execute(request)      -> ejecuta HTTP con headers + auth
```

### 9.2 CQRS Command Pattern

El servicio implementa un patron Command ligero:
- **Request DTOs** (`PayCreditCardRequest`) llegan al Controller
- **Mappers** (`PayCreditCardCommandMapper`) transforman a **Commands** (`PayCreditCardCommand`)
- Los Commands se envian al Service, que los delega al Repository
- Separacion clara: los Request DTOs pertenecen a la capa controller; los Commands a la capa domain

### 9.3 Interceptor Dual (Web + OkHttp)

`RequestHeaderInterceptor` implementa **dos interfaces simultaneamente**:
- **`HandlerInterceptor`** (Spring Web): Captura headers del request entrante y los almacena en MDC
- **`Interceptor`** (OkHttp): Antes de cada request HTTP saliente, lee headers del MDC y los propaga

Esto permite **propagacion transparente de headers** desde el request entrante hasta los requests salientes al domain service. Los 13 headers definidos en `RequestHeadersEnum` se propagan automaticamente.

**Headers propagados:**
```
X-Transactional-Id, access_token, X-Auth-FOH, X-User-Id, X-Role-Code,
X-Application, X-Platform, X-Device-Id, X-Device-UUID, X-Device-Ip,
X-App-Version, X-Model, X-App-Config
```

Ademas, se realiza un **parsing** de headers:
- `X-Platform` -> `X-Plataform` (nota: typo intencional heredado)
- `X-App-Version` -> `X-Version`

### 9.4 Exception Handler (Modo UX)

Configurado con `toh.exception-handler.response-type=UX`:
- Las excepciones se transforman en respuestas formateadas para la App movil
- Incluye `ButtonDetail` con deeplink (`tarjetaoh-home`) para redirigir al usuario
- El error HTTP 422 preserva el mensaje original del backend
- Cualquier otro error HTTP muestra: "Algo inesperado ocurrio. Estamos trabajando para solucionarlo."

### 9.5 Deserializacion Estricta (CustomJsonSerializable)

`CustomJsonSerializable` registra deserializadores `@JsonComponent` que rechazan:
- Parsear un numero entero o booleano como String (lanza excepcion)
- Parsear un valor no-entero como Integer (lanza excepcion)

Esto previene errores silenciosos de conversion de tipos en los request bodies.

### 9.6 Parser/Transformer Pattern

`PaymentParser` transforma las respuestas "crudas" del domain (FOH-oriented) al modelo de dominio UX-oriented:
- `PaymentDetailFohResponse` (con `AmountFohData`, `PaymentFohData`) -> `PaymentDetail` (con `AmountData`, `PaymentData`)
- Manejo de null safety con `Optional.ofNullable().orElse(Collections.emptyList())`

---

## 10. Mapeo a Arquitectura v3

### 10.1 Transformacion

| AS-IS | TO-BE (v3) |
|-------|-----------|
| `us-ux-payment-toh` (BFF) | **`bs-sip-toh-payments`** |
| `us-domain-payment-toh` (Domain) | Absorbido en `bs-sip-toh-payments` |
| Foundation lib (SipCardExecutor) | Eliminada -- integracion directa con core services |
| 2 microservicios separados | 1 microservicio unificado |

### 10.2 Capa v3

- **Capa:** Negocio
- **Clasificacion:** Servicio de escritura transaccional
- **Endpoint convention:** `/bs-sip-toh-payments/v1/*`

### 10.3 Mejoras en v3

| Aspecto | AS-IS | TO-BE (v3) |
|---------|-------|-----------|
| **Idempotency** | No existe | `X-Idempotency-Key` header + MongoDB TTL 24h |
| **Distributed Lock** | No existe | Redis SETNX + TTL 30s (previene pagos duplicados) |
| **Circuit Breaker** | No implementado | Resilience4j por integracion |
| **Virtual Threads** | No habilitado | Habilitado (Java 25+) |
| **Timeouts** | 5s global (Foundation) | `@EndpointTimeout` por tier (3s/5s/10s/15s) |
| **OTP** | No (esta en otro servicio) | Embebido -- llama a us-core-user directamente |
| **Notificaciones** | No aplica | Llama a us-component-notification directamente |
| **Base de datos** | Sin BD propia | MongoDB 7.x (Outbox pattern, Change Streams) |
| **Cache** | Solo Redis (token FOH) | L1 Caffeine + L2 Redis Cluster |
| **Capas** | UX -> Domain -> FOH (3 hops) | Directo a core services (1 hop) |

### 10.4 Endpoints v3 Estimados

Los 7 endpoints actuales se mantienen conceptualmente, pero:
- Se eliminan los intermediarios (domain-payment-toh)
- Se agrega endpoint de OTP para validaciones que lo requieran
- Los paths cambian a `/bs-sip-toh-payments/v1/...`

---

## 11. Deuda Tecnica

### 11.1 Critica (Riesgo Alto)

| # | Hallazgo | Impacto | Riesgo |
|---|----------|---------|--------|
| 1 | **Sin idempotency key en operaciones de pago** | Un retry de red o doble-tap del usuario puede generar **pagos duplicados** en OhPay/AhorraMas | **CRITICO** -- impacto financiero directo |
| 2 | **Sin distributed lock** | Dos requests simultaneos para el mismo usuario pueden ejecutar el mismo pago dos veces | **CRITICO** -- race condition en pagos |
| 3 | **Sin circuit breaker** | Si `us-domain-payment-toh` se degrada, este servicio sigue enviando requests, agotando threads | **ALTO** -- cascading failure |
| 4 | **Sin virtual threads** | Threads de plataforma bloqueados durante I/O (5s por request al domain) | **MEDIO** -- limita throughput |

### 11.2 Moderada

| # | Hallazgo | Impacto |
|---|----------|---------|
| 5 | **Timeout global de 5s sin granularidad** | GET `/details` (lectura simple) y POST `/ohpay` (transaccion financiera) comparten el mismo timeout. Un pago podria necesitar mas tiempo que una consulta |
| 6 | **Double sin BigDecimal para montos** | `amount: Double` en todos los DTOs y Commands. Aritmetica de punto flotante puede causar errores de redondeo en montos financieros |
| 7 | **Mappers manuales sin MapStruct** | 7 clases mapper escritas manualmente. Propenso a errores al agregar nuevos campos (olvidar mapear un campo) |
| 8 | **@CrossOrigin(origins = "*")** | CORS abierto a todos los origenes. En produccion esto deberia restringirse, aunque Apigee probablemente filtra antes |
| 9 | **RequestHeaderInterceptor lanza IllegalArgumentException** | Si falta `X-Auth-FOH`, la excepcion no controlada puede resultar en un 500 generico en lugar de 401 |
| 10 | **PaymentServiceImpl referencia impl directamente** | `private final PaymentRepositoryImpl paymentRepository` -- deberia referenciar la interface `PaymentRepository` |

### 11.3 Baja

| # | Hallazgo | Impacto |
|---|----------|---------|
| 11 | **`//NOSONAR` en multiples campos** | Supresion de warnings de SonarQube en campos que podrian ser `final` o tener mejor encapsulamiento |
| 12 | **Sin tests evidentes para flujos criticos** | JaCoCo configurado pero exclusion amplia (Properties, redis, dto, Test) sugiere cobertura limitada |
| 13 | **Typo en header parsing** | `X-Plataform` (con 'a') es un typo heredado en el mapper de headers, pero ya se propaga asi al domain |
| 14 | **BuildRequest es @Service pero es mas un util** | Semanticamente deberia ser `@Component` ya que construye requests, no contiene logica de negocio |
| 15 | **Redis pool fijo de 8 conexiones** | Hardcodeado en `FoundationConfig` -- deberia ser configurable via properties |

### 11.4 Resumen de Riesgo

```
CRITICO  [##########] Sin idempotency + Sin distributed lock (pagos duplicados)
ALTO     [########--] Sin circuit breaker (cascading failures)
MEDIO    [######----] Sin virtual threads + Timeout unico
BAJO     [####------] Mappers manuales, Double para montos, CORS abierto
```

> **Conclusion:** Este es el servicio con mayor riesgo operacional del ecosistema. Un defecto de duplicacion en pagos tiene impacto financiero directo en los clientes de Financiera OH. La migracion a v3 con idempotency key y distributed lock es **prioritaria**.

---

## 12. Referencias

### 12.1 Documentos de Arquitectura

| Documento | Seccion Relevante |
|-----------|-------------------|
| `docs/architecture/technical-guide-as-is.md` | Seccion 5.1.5 (us-ux-payment-toh), Secciones 7-8 (Patrones, Hallazgos) |
| `docs/architecture/migration-proposal-v3.md` | ux-payments (Capa Negocio) |

### 12.2 Servicios Relacionados

| Servicio | Relacion |
|----------|----------|
| `us-domain-payment-toh` | Domain layer directo -- 7 endpoints espejados |
| `us-gateway-auth-foh` | Proveedor de tokens OAuth2 para sesion FOH |
| `us-core-customer` | Resolucion de customer ID (via Foundation) |
| `us-bs-ohpay` | Servicio de negocio OhPay (accedido via domain) |
| `us-bs-ahorramas` | Servicio de negocio AhorraMas (accedido via domain) |
| `us-core-account` | Servicio core de cuentas (accedido via domain) |

### 12.3 Archivos Clave del Repositorio

| Archivo | Proposito |
|---------|-----------|
| `src/main/java/.../controller/PaymentController.java` | 6 endpoints de pago |
| `src/main/java/.../controller/PaymentValidationController.java` | 1 endpoint de validacion |
| `src/main/java/.../service/impl/PaymentServiceImpl.java` | Logica de negocio + error handling |
| `src/main/java/.../config/foundation/FoundationConfig.java` | Configuracion central: SipCardExecutor, Redis, Auth |
| `src/main/java/.../config/interceptor/RequestHeaderInterceptor.java` | Propagacion de 13 headers |
| `src/main/java/.../repository/impl/PaymentRepositoryImpl.java` | 6 llamadas HTTP al domain |
| `src/main/java/.../service/parser/PaymentParser.java` | Transformacion FOH -> Domain Model |
| `src/main/java/.../utils/BuildRequest.java` | Constructor de SipCardHttpRequest |
| `src/main/resources/application.properties` | Configuracion base |
| `src/main/resources/application-dev.properties` | URL domain service (dev) |

### 12.4 Tecnologias y Librerias

| Tecnologia | Version | Uso |
|------------|---------|-----|
| Java | 21 | Runtime |
| Spring Boot | 3.5.3 | Framework |
| OkHttp | (transitiva via Foundation) | HTTP Client |
| Jedis | (transitiva via Foundation) | Redis Client |
| Lombok | 1.18.30 | Code generation |
| JaCoCo | 0.8.10 | Code coverage |
| Jakarta Validation | (via SB starter) | Bean validation |
