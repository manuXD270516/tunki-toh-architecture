# us-domain-payment-toh

## Documento Tecnico Detallado — Servicio de Dominio de Pagos

> **Clasificacion:** Servicio de Dominio (Capa 3 de 5)
> **Criticidad:** ALTA — Flujo de pago de tarjeta de credito, la operacion mas critica del ecosistema
> **Fecha:** Marzo 2026

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-domain-payment-toh` |
| **groupId** | `pe.indigital.tunki.domain` |
| **version** | `1.0.0` |
| **Spring Boot** | **3.5.0** |
| **Java** | **21** |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Base Path** | `/domain/payment/toh/v2` |
| **Servlet Container** | Tomcat (embebido, default SB) |
| **Archivos Java** | **94 archivos** |
| **Controllers** | 2 (`PaymentController`, `PaymentValidationController`) |
| **@Service** | 4 (`PaymentServiceImpl`, `PaymentValidationServiceImpl`, `CoreAccountServiceImpl`, `BuildRequest`) |
| **@Repository** | 5 implementaciones |
| **Endpoints** | 7 |
| **Virtual Threads** | **No** |
| **Circuit Breaker** | **No** |
| **Redis** | **No** (solo via foundation lib para auth cache) |
| **Spring Security** | **No** |

---

## 2. Proposito

`us-domain-payment-toh` es el servicio de dominio responsable de orquestar la **ejecucion de pagos de tarjeta de credito** en el ecosistema Tunki/Tarjeta OH. Es el flujo de negocio mas critico de toda la plataforma porque maneja transacciones financieras reales.

**Responsabilidades principales:**

1. **Consulta de detalle de pago:** Obtiene informacion de deuda, montos pendientes (mensual, minimo, otro), ITF, fechas de facturacion y pagos en progreso desde FOH.
2. **Pago con Ahorramas:** Ejecuta pagos de tarjeta de credito usando fondos de la cuenta AhorraMas del cliente (cuenta de ahorros FOH).
3. **Pago con OhPay:** Ejecuta pagos de tarjeta de credito usando fondos de la tarjeta de debito OhPay (procesador BBR).
4. **Debito automatico externo:** Genera informacion de facturacion para debito automatico y consulta constancias de pago.
5. **Consulta de metodos de pago:** Agrega cuentas del cliente desde us-core-account, consulta balances en us-bs-ohpay y us-bs-ahorramas, y determina disponibilidad/bloqueo.
6. **Validacion de siguiente paso:** Determina si un pago requiere redireccion a web view (pago anticipado) o puede procesarse inline.

**Diferenciador clave:** Este es el UNICO servicio de dominio que integra con servicios de negocio (`us-bs-ohpay`, `us-bs-ahorramas`) ademas de FOH y `us-core-account`. Los otros servicios de dominio solo hablan con FOH.

---

## 3. Arquitectura Interna

### 3.1 Arbol de Paquetes (94 archivos Java)

```
pe.indigital.tunki.domain.payment/
|
|-- UsDomainPaymentTohApplication.java              # Main class Spring Boot
|
|-- config/
|   |-- foundation/
|   |   +-- FoundationConfig.java                   # Bean HttpExecutor + SipCardExecutor (TTL: 5s)
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java           # MDC logging con headers (HandlerInterceptor)
|   |   +-- RequestHeadersEnum.java                 # 12 headers: X-Transactional-Id, X-User-Id, etc.
|   +-- web/
|       |-- ApplicationConfig.java                  # Configuracion general de aplicacion
|       |-- CustomJsonSerializable.java             # Serializacion JSON personalizada
|       +-- WebConfig.java                          # Registro de interceptors (WebMvcConfigurer)
|
|-- controller/
|   |-- PaymentController.java                      # 6 endpoints: details, ahorramas, ohpay, accounts, debit
|   |-- PaymentValidationController.java            # 1 endpoint: next-step validation
|   |-- request/
|   |   |-- NextStepRequest.java                    # amount, paymentType, paymentTypeCode, token
|   |   |-- PaymentCreditCardRequest.java           # amount, paymentTypeCode
|   |   +-- PaymentDebitRequest.java                # amount, paymentTypeCode
|   +-- response/
|       |-- AmountDataResponse.java                 # Respuesta de montos (mensual/minimo/otro)
|       |-- NextStepResponse.java                   # requiresRedirect, nextUrl
|       |-- PaymentCreditCardResponse.java          # Confirmacion pago tarjeta credito
|       |-- PaymentDataResponse.java                # Datos de pago individual
|       |-- PaymentDebitConfirmationResponse.java   # Constancia debito automatico
|       |-- PaymentDebitResponse.java               # Respuesta generacion debito
|       |-- PaymentDetailResponse.java              # Detalle completo de pago
|       +-- PaymentMethodResponse.java              # Lista metodos de pago (OhPay + Ahorramas)
|
|-- domain/
|   |-- command/
|   |   |-- PaymentCreditCardCommand.java           # Comando pago tarjeta credito
|   |   +-- PaymentDebitCommand.java                # Comando debito automatico
|   |-- enums/
|   |   |-- AhorramasAccountStatus.java             # ACTIVE, BLOCKED, CLOSED, UNKNOWN
|   |   |-- OhpayAccountStatus.java                 # ACTIVE(01), TEMPORARY_BLOCK(02), PERMANENT_BLOCK(03)
|   |   |-- PaymentAccountType.java                 # OHPAY(1, "Tarjeta de Debito"), AHORRAMAS(2, "AhorraMas")
|   |   |-- PaymentAction.java                      # VIEW_MOVEMENTS, NEW_PAYMENT, WEB_VIEW
|   |   |-- PaymentAmountType.java                  # MONTHLY(1), MINIMUM(2), OTHER(3)
|   |   +-- PaymentType.java                        # AHORRAMAS, OHPAY, DEBIT
|   +-- model/
|       |-- AccountDetail.java                      # Detalle cuenta core
|       |-- AhorramasAccountDetail.java             # Detalle cuenta Ahorramas
|       |-- AmountData.java                         # Monto con tipo (mensual/minimo/otro)
|       |-- Balance.java                            # Balance con formato (balance + formattedBalance)
|       |-- OhpayAccountDetail.java                 # Detalle cuenta OhPay (status)
|       |-- PaymentCreditCard.java                  # Resultado pago tarjeta (email, name, txAmount, txDate)
|       |-- PaymentData.java                        # Datos pago individual (transactionType, amount)
|       |-- PaymentDebit.java                       # Resultado debito
|       |-- PaymentDebitConfirmation.java           # Constancia debito
|       |-- PaymentDetail.java                      # Modelo principal: deuda, montos, ITF, pagos en progreso
|       +-- SourceTypeCoreAccount.java              # OHPAY("BBR_PROCESSOR"), AHORRAMAS("SAVINGS_FOH")
|
|-- mapper/ (9 mappers)
|   |-- AccountDetailMapper.java                    # CoreAccountResponse -> AccountDetail
|   |-- AhorramasAccountDetailMapper.java           # AhorramasAccountDetailResponse -> AhorramasAccountDetail
|   |-- OhpayAccountDetailMapper.java               # ProcessorEntityResponse -> OhpayAccountDetail
|   |-- PaymentCreditCardCommandMapper.java         # Request -> Command
|   |-- PaymentCreditCardMapper.java                # PaymentCreditCard -> Response
|   |-- PaymentDebitCommandMapper.java              # Request -> Command
|   |-- PaymentDebitConfirmationMapper.java         # Model -> Response
|   |-- PaymentDebitMapper.java                     # Model -> Response
|   +-- PaymentDetailMapper.java                    # PaymentDetail -> Response
|
|-- repository/
|   |-- AhorramasAccountRepository.java             # Interface: balance + account detail
|   |-- CoreAccountRepository.java                  # Interface: accounts por userId y sourceType
|   |-- OhpayAccountRepository.java                 # Interface: balance OhPay
|   |-- OhpayProcessorEntityAccountRepository.java  # Interface: detalle cuenta via processor entity
|   |-- PaymentRepository.java                      # Interface: 5 operaciones FOH (detalle, pagos, debito)
|   |-- impl/
|   |   |-- AhorramasAccountRepositoryImpl.java     # -> us-bs-ahorramas-service
|   |   |-- CoreAccountRepositoryImpl.java          # -> us-core-account-service
|   |   |-- OhpayAccountRepositoryImpl.java         # -> us-bs-ohpay-service
|   |   |-- OhpayProcessorEntityAccountRepositoryImpl.java  # -> us-gateway-processor-entity-service
|   |   +-- PaymentRepositoryImpl.java              # -> FOH API (5 endpoints pasarela de pagos)
|   +-- domain/
|       |-- bsahorramas/
|       |   |-- AhorramasAccountDetailResponse.java
|       |   +-- AhorramasBalanceResponse.java
|       |-- bsohpay/
|       |   +-- OhpayBalanceResponse.java
|       |-- coreaccount/
|       |   +-- CoreAccountResponse.java
|       |-- foh/
|       |   |-- request/
|       |   |   |-- AhorramasFohRequest.java        # Extiende BasePaymentCreditCardFohRequest
|       |   |   |-- BasePaymentCreditCardFohRequest.java  # codigoTipoProducto(1), monto, codigoTipoPago
|       |   |   |-- OhPaymentFohRequest.java        # Extiende BasePaymentCreditCardFohRequest
|       |   |   +-- PaymentDebitFohRequest.java     # codigoTipoProducto(1), monto, codigoTipoPago
|       |   +-- response/
|       |       |-- AmountDataFoh.java
|       |       |-- BaseFohResponse.java            # Generica: codigo, mensaje, data<T>
|       |       |-- PaymentCreditCardFohResponse.java
|       |       |-- PaymentCreditCardFohResponseWrapper.java
|       |       |-- PaymentDataFoh.java
|       |       |-- PaymentDebitConfirmationFohResponse.java
|       |       |-- PaymentDebitConfirmationFohResponseWrapper.java
|       |       |-- PaymentDebitFohResponse.java
|       |       |-- PaymentDebitFohResponseWrapper.java
|       |       |-- PaymentDetailFohResponse.java
|       |       +-- PaymentDetailFohResponseWrapper.java
|       +-- processorentity/
|           +-- OhpayProcessorEntityAccountResponse.java
|
|-- service/
|   |-- CoreAccountService.java                     # Interface
|   |-- PaymentService.java                         # Interface
|   |-- PaymentValidationService.java               # Interface
|   |-- impl/
|   |   |-- CoreAccountServiceImpl.java             # Consulta cuentas en us-core-account + processor entity
|   |   |-- PaymentServiceImpl.java                 # PRINCIPAL: orquesta pagos, validaciones, metodos
|   |   +-- PaymentValidationServiceImpl.java       # Logica next-step (redirect a web view)
|   +-- parser/ (6 parsers)
|       |-- AhorramasBalanceResponseParser.java     # BS response -> Balance
|       |-- OhpayBalanceResponseParser.java         # BS response -> Balance
|       |-- PaymentCreditCardParser.java            # Command -> FohRequest, FohResponse -> Model
|       |-- PaymentDebitConfirmationParser.java     # FohResponse -> Model
|       |-- PaymentDebitParser.java                 # Command -> FohRequest, FohResponse -> Model
|       +-- PaymentDetailParser.java                # FohResponse -> PaymentDetail
|
+-- utils/
    |-- BuildRequest.java                           # @Service: construye SipCardHttpRequest con headers FOH
    |-- Constants.java                              # Constantes: codigos, mensajes, headers adicionales
    |-- HeaderConstants.java                        # CHANNEL_CODE, CLIENT_ID, USER_ID, AUTHORIZATION
    +-- RequestContextUtil.java                     # Obtiene HttpServletRequest del contexto actual
```

### 3.2 Distribucion por Paquete

| Paquete | Archivos | Descripcion |
|---------|----------|-------------|
| `controller/` | 2 controllers + 3 requests + 8 responses = **13** | Capa REST |
| `domain/` | 2 commands + 6 enums + 11 models = **19** | Modelo de dominio |
| `mapper/` | **9** | Transformaciones entre capas |
| `repository/` | 5 interfaces + 5 impls + 15 DTOs = **25** | Acceso a servicios externos |
| `service/` | 3 interfaces + 3 impls + 6 parsers = **12** | Logica de negocio |
| `config/` | **5** | Configuracion (foundation, interceptor, web) |
| `utils/` | **4** | Utilidades (BuildRequest, Constants, Headers) |
| Root | **1** | Application main |
| **Total** | **88** | (mas 6 archivos test = 94 en glob) |

---

## 4. Diagrama de Flujo

### 4.1 Flujo General de Integraciones

```mermaid
graph TB
    subgraph "Capa UX"
        UX_PAY["us-ux-payment-toh<br/>(BFF Pagos)"]
    end

    subgraph "us-domain-payment-toh"
        PC["PaymentController<br/>6 endpoints"]
        PVC["PaymentValidationController<br/>1 endpoint"]
        PS["PaymentServiceImpl<br/>Orquestador principal"]
        PVS["PaymentValidationServiceImpl<br/>Logica next-step"]
        CAS["CoreAccountServiceImpl<br/>Consulta cuentas"]
        BR["BuildRequest<br/>Construccion requests FOH"]
    end

    subgraph "Repositorios"
        PR["PaymentRepositoryImpl<br/>5 operaciones FOH"]
        AR["AhorramasAccountRepositoryImpl<br/>Balance + detalle"]
        OR["OhpayAccountRepositoryImpl<br/>Balance OhPay"]
        CR["CoreAccountRepositoryImpl<br/>Cuentas habilitadas"]
        PER["OhpayProcessorEntityAccountRepositoryImpl<br/>Detalle procesador"]
    end

    subgraph "Servicios Externos"
        FOH["FOH API<br/>apis.tarjetaoh.com.pe<br/>/pasarelapagos/v1/*"]
        BS_AH["us-bs-ahorramas-service<br/>10.104.13.39:8080"]
        BS_OH["us-bs-ohpay-service<br/>10.104.6.155:8080"]
        CORE["us-core-account-service<br/>10.104.11.137:8080"]
        PROC["us-gateway-processor-entity<br/>10.104.3.29:8080"]
    end

    UX_PAY --> PC & PVC
    PC --> PS
    PVC --> PVS

    PS --> PR & AR & OR & CAS
    PVS --> PR
    CAS --> CR & PER

    PR --> BR --> FOH
    AR --> BS_AH
    OR --> BS_OH
    CR --> CORE
    PER --> PROC

    style PC fill:#4dabf7,stroke:#1971c2,color:#fff
    style PVC fill:#4dabf7,stroke:#1971c2,color:#fff
    style PS fill:#ff6b6b,stroke:#e03131,color:#fff
    style FOH fill:#ffd43b,stroke:#f59f00,color:#000
    style BS_AH fill:#69db7c,stroke:#2b8a3e,color:#000
    style BS_OH fill:#69db7c,stroke:#2b8a3e,color:#000
    style CORE fill:#da77f2,stroke:#9c36b5,color:#fff
    style PROC fill:#da77f2,stroke:#9c36b5,color:#fff
```

### 4.2 Flujo de Pago con OhPay (Caso mas Complejo)

```mermaid
sequenceDiagram
    participant UX as us-ux-payment-toh
    participant DOM as us-domain-payment-toh
    participant FOH as FOH API (pasarelapagos)
    participant CORE as us-core-account
    participant BSOH as us-bs-ohpay
    participant PROC as us-gw-processor-entity

    UX->>DOM: POST /domain/payment/toh/v2/ohpay
    Note over DOM: Headers: X-User-Id, X-Auth-FOH,<br/>X-Transactional-Id, X-App-Config

    DOM->>FOH: GET /pasarelapagos/v1/detalle-pago/1
    FOH-->>DOM: PaymentDetail (deuda, montos, ITF)

    Note over DOM: Validaciones:<br/>1. adjustAmountByPaymentType<br/>2. validateMaxAmountPayment<br/>3. adjustCommandAmountWithItf

    DOM->>FOH: POST /pasarelapagos/v1/pago-ohpay
    Note over FOH: {codigoTipoProducto: 1,<br/>monto: X, codigoTipoPago: Y}
    FOH-->>DOM: PaymentCreditCardFohResponse

    alt code == 329 (Pago fallido)
        alt X-App-Config contains "SIP"
            DOM-->>UX: BusinessException("Tu pago con tarjeta de debito SIP, no fue exitoso")
        else
            DOM-->>UX: BusinessException(response.message)
        end
    else code == 0 (Exito)
        DOM-->>UX: PaymentCreditCardResponse (email, name, txAmount, txDate, txNumber)
    end
```

### 4.3 Flujo de Consulta de Metodos de Pago

```mermaid
sequenceDiagram
    participant UX as us-ux-payment-toh
    participant DOM as us-domain-payment-toh
    participant CORE as us-core-account
    participant PROC as us-gw-processor-entity
    participant BSOH as us-bs-ohpay
    participant BSAH as us-bs-ahorramas

    UX->>DOM: GET /domain/payment/toh/v2/accounts
    Note over DOM: Header: X-User-Id

    DOM->>CORE: GET /accounts?userId=X&enabled=true&sourceType=BBR_PROCESSOR&sourceType=SAVINGS_FOH
    CORE-->>DOM: List<Account> (cuentas habilitadas)

    alt Existe cuenta OHPAY
        DOM->>BSOH: GET /ohpay/account/balance
        BSOH-->>DOM: OhpayBalanceResponse (balance)

        DOM->>CORE: GET /accounts/enabled?userId=X&sourceType=BBR_PROCESSOR
        CORE-->>DOM: Account (externalPersonalId, externalAccountId)

        DOM->>PROC: GET /bbr/processor/customer/{extPersonalId}/account/{extAccountId}
        PROC-->>DOM: OhpayProcessorEntityAccountResponse (statusCode)

        Note over DOM: OhpayAccountStatus: ACTIVE(01),<br/>TEMPORARY_BLOCK(02), PERMANENT_BLOCK(03)
    else No existe
        Note over DOM: Default method: isActive=false, balance=0
    end

    alt Existe cuenta AHORRAMAS
        DOM->>BSAH: GET /account/balance
        BSAH-->>DOM: AhorramasBalanceResponse

        DOM->>BSAH: GET /account/details
        BSAH-->>DOM: AhorramasAccountDetailResponse (status)

        Note over DOM: AhorramasAccountStatus: ACTIVE,<br/>BLOCKED, CLOSED, UNKNOWN
    else No existe
        Note over DOM: Default method: isActive=false, balance=0
    end

    DOM-->>UX: PaymentMethodResponse {methods: [OhPay, Ahorramas]}
```

---

## 5. Endpoints REST

### 5.1 PaymentController (`/domain/payment/toh/v2`)

| # | Metodo | Path | Descripcion | Request | Response |
|---|--------|------|-------------|---------|----------|
| 1 | `GET` | `/details` | Detalle de pago (deuda, montos, ITF) | Header: `X-User-Id`, Query: `paymentType?` | `PaymentDetailResponse` |
| 2 | `POST` | `/ahorramas` | Ejecutar pago con cuenta AhorraMas | `PaymentCreditCardRequest` (amount, paymentTypeCode) | `PaymentCreditCardResponse` |
| 3 | `POST` | `/ohpay` | Ejecutar pago con tarjeta debito OhPay | `PaymentCreditCardRequest` (amount, paymentTypeCode) | `PaymentCreditCardResponse` |
| 4 | `GET` | `/accounts` | Metodos de pago disponibles | Header: `X-User-Id` | `PaymentMethodResponse` |
| 5 | `POST` | `/debit/billing` | Generar informacion facturacion debito | `PaymentDebitRequest` (amount, paymentTypeCode) | `PaymentDebitResponse` |
| 6 | `GET` | `/debit/confirmation/{orderNumber}` | Constancia de pago debito | PathVar: `orderNumber` | `PaymentDebitConfirmationResponse` |

### 5.2 PaymentValidationController (`/domain/payment/toh/v2/validation`)

| # | Metodo | Path | Descripcion | Request | Response |
|---|--------|------|-------------|---------|----------|
| 7 | `POST` | `/next-step` | Validar si requiere redireccion web view | `NextStepRequest` (amount, paymentType, paymentTypeCode, token) | `NextStepResponse` |

### 5.3 Detalle de Endpoints Criticos

**Endpoint 1 — GET /details (con paymentType):**
Cuando se proporciona `paymentType` (AHORRAMAS, OHPAY, DEBIT), el servicio ademas de obtener el detalle de FOH, calcula el `fieldToSelect` automatico:
- Para DEBIT: selecciona basado en si existe monto mensual > 0 o minimo > 0.
- Para AHORRAMAS/OHPAY: compara el balance de la cuenta con los montos disponibles para determinar cual puede cubrir.

**Endpoint 3 — POST /ohpay (manejo especial de error 329):**
El pago OhPay tiene un manejo especial de error. Cuando FOH retorna codigo 329, el servicio verifica el header `X-App-Config`:
- Si contiene "SIP": lanza mensaje generico "Tu pago con tarjeta de debito SIP, no fue exitoso".
- Si no contiene "SIP": propaga el mensaje original de FOH.

**Endpoint 7 — POST /next-step (logica de redireccion):**
Determina si el pago necesita redireccion a web view para pago anticipado:
- Si paymentAmountType es MONTHLY o MINIMUM: no requiere redireccion.
- Si amount == maximumLimitAmount: no requiere redireccion.
- Si hay pago pendiente y amount > monthlyAmount: requiere redireccion.
- Si amount < 1.0: lanza BusinessException.
- URL de redireccion: `{PAYMENT_WEB_VIEW_URL}?source=app-sip&amount={amount}&token={token}`.

### 5.4 Validaciones de Pago (applyPaymentValidations)

Tres validaciones secuenciales antes de ejecutar pago con Ahorramas u OhPay:

1. **adjustAmountByPaymentType:** Si tipo es OTHER, valida monto minimo S/1.00. Si tipo es MONTHLY o MINIMUM, reemplaza el monto del request con el monto real del detalle FOH.
2. **validateMaxAmountPayment:** Verifica que el monto no exceda `maximumLimitAmount`. Mensaje: "Solo puedes pagar la deuda que tienes pendiente".
3. **adjustCommandAmountWithItf:** Calcula ITF (Impuesto a Transacciones Financieras) y suma al monto. Formula: `units = floor(amount / itfMinimum)`, `totalItf = units * (itfMinimum * itf)`, `finalAmount = amount + totalItf`.

---

## 6. Dependencias Maven

### 6.1 Spring Boot Starters

| Dependencia | Proposito |
|-------------|-----------|
| `spring-boot-starter-web` | REST API con Tomcat embebido |
| `spring-boot-starter-actuator` | Endpoints health, info, metrics |
| `spring-boot-starter-validation` | Bean validation (Jakarta) |
| `spring-boot-starter-test` | Testing (scope: test) |

### 6.2 Librerias Internas Tunki

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `foundation-toh-spring-boot-httpclient` | 3.18.10 | SipCardExecutor, HttpExecutor, PostmanInterceptor, auto-auth FOH |
| `foh-response-validator` | 3.18.10 | Anotacion `@FohResponseValidate` para validacion automatica de respuestas FOH |
| `tunki-common` | 1.5.0 | Utilidades compartidas del ecosistema |

### 6.3 Otras

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `lombok` | 1.18.30 | Reduccion de boilerplate |

### 6.4 Plugins de Build

| Plugin | Version | Proposito |
|--------|---------|-----------|
| `spring-boot-maven-plugin` | (parent) | Empaquetado ejecutable |
| `jacoco-maven-plugin` | 0.8.10 | Cobertura de codigo (excluye: Properties, redis, dto, Test) |

### 6.5 Repositorios Maven

- **Azure DevOps Artifacts:** `BackendArtifactsInDigitalpePro@Local` — repositorio privado para librerias internas.

---

## 7. Integraciones

### 7.1 Mapa de Integraciones

| # | Servicio | URL (dev) | Protocolo | Timeout | Tipo | Endpoints Usados |
|---|----------|-----------|-----------|---------|------|------------------|
| 1 | **FOH API** | `https://apis.tarjetaoh.com.pe/qas/` | HTTPS | **5s** (HTTP client TTL) | API Gateway externa | 5 endpoints pasarelapagos |
| 2 | **us-bs-ahorramas-service** | `http://10.104.13.39:8080` | HTTP | 5s | Servicio negocio interno | `/account/balance`, `/account/details` |
| 3 | **us-bs-ohpay-service** | `http://10.104.6.155:8080` | HTTP | 5s | Servicio negocio interno | `/ohpay/account/balance` |
| 4 | **us-core-account-service** | `http://10.104.11.137:8080` | HTTP | 5s | Servicio core interno | `/accounts/enabled`, `/accounts` |
| 5 | **us-gateway-processor-entity** | `http://10.104.3.29:8080` | HTTP | 5s | Gateway interno | `/bbr/processor/customer/{id}/account/{id}` |

### 7.2 Detalle de Integracion FOH (Pasarela de Pagos)

Todas las llamadas a FOH pasan por `SipCardExecutor` con autenticacion OAuth2 automatica (foundation lib) y headers especificos:

| Operacion | Metodo | Path FOH | Anotacion | Notas |
|-----------|--------|----------|-----------|-------|
| Detalle de pago | GET | `/pasarelapagos/v1/detalle-pago/{code}` | `@FohResponseValidate(ignoreCodes={301,302})` | Ignora codigos 301/302 |
| Pago Ahorramas | POST | `/pasarelapagos/v1/pago-ahorramas` | `@FohResponseValidate` (default) | Valida respuesta completa |
| Pago OhPay | POST | `/pasarelapagos/v1/pago-ohpay` | `@FohResponseValidate(ignoreCodes={329})` | Ignora 329 (manejo custom) |
| Token debito | POST | `/pasarelapagos/v1/token-pago` | `@FohResponseValidate` (default) | Genera token para web view |
| Constancia debito | GET | `/pasarelapagos/v1/constancia-pago/{orderNumber}` | `@FohResponseValidate` (default) | Consulta constancia |

**Headers FOH requeridos:**
- `Authorization: Bearer {X-Auth-FOH}` — token OAuth2 de FOH
- `codigo-canal: 14` — canal SIP
- `x-api-key: {CLIENT_ID}` — API key del cliente
- `X-Transactional-Id` — ID transaccional para trazabilidad
- `X-Plataform` (mapeado desde `x-platform`)
- `X-Version` (mapeado desde `x-app-version`)
- `X-App-Config` — configuracion de aplicacion (determina SIP vs no-SIP)
- `Content-Type: application/json`

### 7.3 Detalle de Integracion us-core-account

`CoreAccountRepositoryImpl` realiza dos tipos de consultas:

1. **getAccount(userId, sourceType):** Obtiene una cuenta especifica por tipo de origen (BBR_PROCESSOR o SAVINGS_FOH).
   - Path: `GET /accounts/enabled?userId={userId}&sourceType={sourceType}`
   - No usa autenticacion FOH (`foh=false` en BuildRequest).

2. **getAccounts(userId, sourceTypes):** Obtiene multiples cuentas habilitadas.
   - Path: `GET /accounts?userId={userId}&enabled=true&sourceType=BBR_PROCESSOR&sourceType=SAVINGS_FOH`
   - Construye query params manualmente concatenando sourceType.

### 7.4 Detalle de Integracion us-bs-ohpay

`OhpayAccountRepositoryImpl` consulta el balance de la cuenta OhPay:
- Path: `GET /ohpay/account/balance`
- No usa autenticacion FOH.
- Respuesta: `OhpayBalanceResponse` con balance numerico.

### 7.5 Detalle de Integracion us-bs-ahorramas

`AhorramasAccountRepositoryImpl` realiza dos operaciones:
- `GET /account/balance` — balance de la cuenta Ahorramas.
- `GET /account/details` — detalle de cuenta (incluye estado: Activo, Bloqueado, Cancelado).

### 7.6 Detalle de Integracion us-gateway-processor-entity

`OhpayProcessorEntityAccountRepositoryImpl` consulta el estado de la cuenta en el procesador BBR:
- Path: `GET /bbr/processor/customer/{externalPersonalId}/account/{externalAccountId}`
- Los IDs externos provienen de us-core-account (campo `externalPersonalId` y `externalAccountId`).
- Respuesta: incluye `statusCode` (01=Activa, 02=Bloqueo temporal, 03=Bloqueo permanente).

---

## 8. Configuracion

### 8.1 application.properties (base)

```properties
# Identidad
appName=us-domain-payment-toh
spring.application.name=us-domain-payment-toh

# Deployment (variables de entorno)
environment=${APP_ENVIRONMENT}
image.tag=${AZURE_DEVOPS_BUILD_VERSION:0}
server.port=${APP_PORT:8080}
spring.profiles.active=${APP_ENVIRONMENT}
version=release-${APP_RELEASE:0}

# Foundation HTTP Client
foundation.httpclient.ttl=${HTTP_CLIENT_TTL:5}    # 5 segundos TTL

# Actuator
management.endpoints.web.exposure.include=health, info, metrics

# Logging
logging.level.ROOT=INFO
```

### 8.2 application-dev.properties (desarrollo/QA)

```properties
# FOH API Gateway
services-api.gateway.foh.base-url=https://apis.tarjetaoh.com.pe/qas/
services-api.gateway.foh.client-id=jTEwCz6tepE2HiYLWqGXuOG37Ge8jcOrALfuomCOxrz0sOAN
services-api.gateway.foh.channel-code=14

# Servicios de negocio internos
services-api.bs.ahorramas.base-url=http://10.104.13.39:8080
services-api.bs.ohpay.base-url=http://10.104.6.155:8080

# Servicio core interno
services-api.core.account.base-url=http://10.104.11.137:8080

# Gateway interno
services-api.gateway.processor.entity.base-url=http://10.104.3.29:8080

# Web view para pago anticipado
services-web-view.payment.url=http://qas-enlinea.bolsadetrabajooh.pe/tarjeta-credito/pagar/pago-anticipado

# Configuracion de producto
ux-ahorramas.code=1
```

### 8.3 Variables de Entorno Requeridas

| Variable | Default | Proposito |
|----------|---------|-----------|
| `APP_ENVIRONMENT` | (requerido) | Perfil Spring: dev, qa, uat, prod |
| `APP_PORT` | 8080 | Puerto del servicio |
| `HTTP_CLIENT_TTL` | 5 | TTL del HTTP client en segundos |
| `FOH_URL` | `https://apis.tarjetaoh.com.pe/qas/` | URL base FOH |
| `CLIENT_TOH` | (API key QAS) | API key para FOH |
| `BS_AHORRAMAS_SERVICE` | `http://10.104.13.39:8080` | URL us-bs-ahorramas |
| `US_BS_OHPAY_SERVICE` | `http://10.104.6.155:8080` | URL us-bs-ohpay |
| `US_CORE_ACCOUNT` | `http://10.104.11.137:8080` | URL us-core-account |
| `US_GATEWAY_PROCESSOR_ENTITY` | `http://10.104.3.29:8080` | URL processor entity |
| `PAYMENT_WEB_VIEW_URL` | (URL QAS) | URL redireccion web view pago anticipado |
| `AHORRAMAS_CODE` | 1 | Codigo tipo producto Ahorramas |

---

## 9. Patrones

### 9.1 Foundation Library (SipCardExecutor Pattern)

Todos los repositorios usan el patron `SipCardExecutor` de la libreria foundation:

1. `BuildRequest.execute()` construye un `SipCardHttpRequest` con headers, URL, metodo y body.
2. `SipCardExecutor.execute()` ejecuta el HTTP request con el `HttpExecutor` configurado (SSL, TTL 5s).
3. Para llamadas a FOH, `BuildRequest` agrega automaticamente headers de autenticacion (Authorization Bearer, canal, API key).
4. Para llamadas a servicios internos (core-account, bs-ohpay, bs-ahorramas), el parametro `foh=false` omite los headers de autenticacion FOH.

### 9.2 foh-response-validator

La anotacion `@FohResponseValidate` (nivel clase y metodo) valida automaticamente las respuestas de FOH:

- **Nivel clase:** `PaymentRepositoryImpl` esta anotada con `@FohResponseValidate`, aplicando validacion a todos los metodos.
- **Nivel metodo con ignoreCodes:** Algunos metodos ignoran codigos de respuesta especificos:
  - `getPaymentDetail()`: ignora codigos 301 y 302 (posibles estados intermedios).
  - `payWithOhPay()`: ignora codigo 329 (pago fallido, manejado manualmente en `PaymentServiceImpl`).

### 9.3 Multi-Source Payment Routing

El servicio implementa un patron de enrutamiento multi-fuente para pagos:

```
PaymentType.AHORRAMAS  -> AhorramasAccountRepository -> us-bs-ahorramas -> FOH (/pago-ahorramas)
PaymentType.OHPAY      -> OhpayAccountRepository     -> us-bs-ohpay    -> FOH (/pago-ohpay)
PaymentType.DEBIT      -> PaymentRepository           -> FOH (/token-pago + /constancia-pago)
```

Cada fuente de pago tiene su propio:
- **Repository** separado para consultar balance y estado de cuenta.
- **Enum de estado** (OhpayAccountStatus, AhorramasAccountStatus) con logica de bloqueo.
- **Request FOH** (AhorramasFohRequest, OhPaymentFohRequest) que extienden `BasePaymentCreditCardFohRequest`.
- **Logica de seleccion automatica** de monto (`determineFieldToSelect`) basada en balance disponible.

### 9.4 Payment-in-Progress Detection

`PaymentServiceImpl.hasPaymentInProgress()` detecta pagos en curso analizando la lista de pagos del detalle FOH:

- Filtra pagos con `transactionType == "PAGO EN PROCESO"`.
- Suma los montos de transacciones en progreso.
- Si la suma > 0: marca `hasPaymentInProgress = true`.
- Si la suma >= `maximumLimitAmount`: marca `hasTotalPaymentInProgress = true` (no se puede pagar mas).

### 9.5 ITF (Impuesto a Transacciones Financieras)

El calculo de ITF se aplica automaticamente antes de enviar el pago a FOH:

```
units = floor(amount / itfMinimum)
totalItf = units * (itfMinimum * itf)
finalAmount = amount + totalItf
```

Si `itf`, `itfMinimum` son null o <= 0, no se aplica ajuste.

### 9.6 Header Propagation via MDC

`RequestHeaderInterceptor` (HandlerInterceptor) registra 12 headers de request en MDC para logging:
- `X-Transactional-Id`, `access_token`, `X-Auth-FOH`, `X-User-Id`, `X-Role-Code`, `X-Application`, `X-Platform`, `X-Device-Id`, `X-Device-UUID`, `X-Device-Ip`, `X-App-Version`, `X-Model`, `X-App-Config`.

Esto permite que todos los logs de un request contengan informacion de trazabilidad sin inyectar headers manualmente en cada metodo.

### 9.7 Graceful Degradation en Payment Methods

Al consultar metodos de pago (`getPaymentMethods`), si falla la consulta de balance o estado de una cuenta (OhPay o Ahorramas), el servicio:
1. Loguea warning: `"Failed to get {type} payment method for user {}: {}"`.
2. Retorna un metodo default con `isActive=false`, `balance=0.0`, `hasFunds=false`, `isBlocked=false`.

Esto evita que un fallo en un servicio de negocio impida mostrar el otro metodo de pago.

---

## 10. Mapeo v3

### 10.1 Destino en Arquitectura v3

En la arquitectura v3 (migration-proposal-v3.md), `us-domain-payment-toh` es **absorbido completamente** por:

| Servicio v3 | Capa | Feature |
|-------------|------|---------|
| **ux-payments** | Business (Capa 2) | F09: Pago con OhPay, F10: Pago con Ahorramas, F11: Pago con debito externo |

### 10.2 Eliminacion de la Capa de Dominio

En v3, la capa de dominio de pagos desaparece. `bs-sip-toh-payments` integra directamente con:
- **FOH API** (endpoints /pasarelapagos/v1/*) — los 5 endpoints actuales.
- **us-core-account** — consulta de cuentas habilitadas.
- **us-bs-ohpay** — balance OhPay (puede eliminarse si se integra directo con procesador BBR).
- **us-bs-ahorramas** — balance y detalle Ahorramas.
- **us-gateway-processor-entity** — estado de cuenta procesador.
- **us-core-user** — OTP embebido (nuevo en v3, reemplaza validacion externa).
- **us-component-notification** — notificaciones de pago (nuevo en v3).

### 10.3 Mejoras v3 para ux-payments

| Mejora | Descripcion | Implementacion |
|--------|-------------|----------------|
| **Idempotency Key** | Prevenir pagos duplicados | Header `X-Idempotency-Key`, MongoDB TTL 24h |
| **Distributed Lock** | Evitar doble ejecucion concurrente | Redis SETNX + TTL 30s por userId+paymentType |
| **Circuit Breaker** | Proteccion contra fallos de FOH | Resilience4j por integracion |
| **Per-Endpoint Timeout** | Timeouts diferenciados | Tier 3 (10s) para pagos, Tier 2 (5s) para consultas |
| **Virtual Threads** | Mejor concurrencia | `spring.threads.virtual.enabled=true` |
| **OTP Embebido** | Validacion OTP directa | Llamada a us-core-user (sin ux-security) |
| **MongoDB** | Registro de transacciones | Change Streams para outbox pattern |

### 10.4 Endpoint Mapping v3

| Endpoint Actual (domain) | Endpoint v3 (ux-payments) |
|--------------------------|---------------------------|
| `GET /domain/payment/toh/v2/details` | `GET /bs-sip-toh-payments/v1/payment-detail` |
| `POST /domain/payment/toh/v2/ahorramas` | `POST /bs-sip-toh-payments/v1/pay-ahorramas` |
| `POST /domain/payment/toh/v2/ohpay` | `POST /bs-sip-toh-payments/v1/pay-ohpay` |
| `GET /domain/payment/toh/v2/accounts` | `GET /bs-sip-toh-payments/v1/payment-methods` |
| `POST /domain/payment/toh/v2/debit/billing` | `POST /bs-sip-toh-payments/v1/debit-billing` |
| `GET /domain/payment/toh/v2/debit/confirmation/{orderNumber}` | `GET /bs-sip-toh-payments/v1/debit-confirmation/{orderNumber}` |
| `POST /domain/payment/toh/v2/validation/next-step` | `POST /bs-sip-toh-payments/v1/validate-next-step` |

---

## 11. Deuda Tecnica

### 11.1 Hallazgos Criticos

| # | Hallazgo | Severidad | Impacto | Riesgo |
|---|----------|-----------|---------|--------|
| 1 | **Sin circuit breaker para pago** | **CRITICA** | Un fallo en FOH bloquea threads hasta timeout (5s). En un servicio de pagos, esto puede causar cascading failures y degradar toda la experiencia de usuario. | Cascading failure en flujo financiero |
| 2 | **Sin idempotency** | **CRITICA** | No hay proteccion contra pagos duplicados. Si el cliente reintenta un POST `/ohpay` o `/ahorramas` por timeout de red, puede ejecutar el pago dos veces. | Cobro doble al usuario |
| 3 | **Sin distributed lock** | **ALTA** | Requests concurrentes del mismo usuario pueden ejecutar pagos simultaneos sin coordinacion. | Doble cobro concurrente |
| 4 | **Virtual threads deshabilitado** | **MEDIA** | Con 5 integraciones HTTP externas, los threads de plataforma se bloquean en I/O. En cargas altas, el pool de threads de Tomcat se agota. | Thread starvation bajo carga |
| 5 | **Sin Redis propio** | **MEDIA** | No hay cache de balances ni estados de cuenta. Cada request de payment-methods genera 4-5 llamadas HTTP. Solo usa Redis via foundation lib para auth cache. | Latencia innecesaria en consultas |
| 6 | **Timeout uniforme 5s** | **MEDIA** | Todos los HTTP calls usan el mismo TTL de 5s via foundation. Pagos deberian tener timeout mas alto (10-15s) que consultas de balance (3-5s). | Falsos timeouts en pagos vs latencia en consultas |
| 7 | **Sin Spring Security** | **MEDIA** | Seguridad delegada a Apigee. Cualquier request directo al pod sin pasar por Apigee puede ejecutar pagos. | Acceso no autorizado en red interna |
| 8 | **Credenciales en properties** | **MEDIA** | `client-id` de FOH hardcodeado como default en application-dev.properties. | Exposicion de credenciales en repositorio |
| 9 | **@CrossOrigin(origins = "*")** | **BAJA** | Permite requests de cualquier origen. No es critico en servicio de dominio (no expuesto a internet), pero es mala practica. | CORS abierto en servicio interno |
| 10 | **Logica duplicada determineFieldToSelect** | **BAJA** | `determineFieldToSelect` y `determineFieldToSelectDebit` duplican logica de seleccion de tipo de monto. | Mantenibilidad reducida |

### 11.2 Deuda por Integracion

| Integracion | Deuda | Recomendacion v3 |
|-------------|-------|-------------------|
| FOH API | Sin circuit breaker, sin retry, sin fallback | Resilience4j con CB + retry + fallback |
| us-bs-ohpay | Sin CB, sin cache de balance | CB + cache L2 Redis (TTL: 30s) |
| us-bs-ahorramas | Sin CB, sin cache de balance | CB + cache L2 Redis (TTL: 30s) |
| us-core-account | Sin CB, query params construidos manualmente | CB + WebClient reactivo |
| us-gw-processor-entity | Sin CB, path variables concatenadas | CB + UriTemplate |

### 11.3 Deuda de Codigo

1. **PaymentServiceImpl.payWithOhPay:** Logica de error 329 con `Integer.valueOf(OHPAY_PAYMENT_FAILED_CODE).equals(response.getCode())` deberia ser `Integer.valueOf(329).equals(...)` o mejor aun, usar constante directa.
2. **CoreAccountRepositoryImpl.getAccounts:** Construye query string manualmente concatenando `"sourceType="`. Deberia usar `UriComponentsBuilder`.
3. **BaseFohResponse:** Usa `Integer` para `code` (nullable) pero se compara con boxing/unboxing, riesgo de NPE.
4. **PaymentServiceImpl:** Inyecta `CoreAccountServiceImpl` (clase concreta) en lugar de `CoreAccountService` (interfaz).
5. **`determineFieldToSelect`:** Contiene logica duplicada en la condicion del `else if` (repite `amount1.isPresent() && balance >= amount1.get().getPaymentAmount()`) que ya fue evaluada en el `if`.

---

## 12. Referencias

### 12.1 Documentos Relacionados

| Documento | Path | Relevancia |
|-----------|------|------------|
| Guia tecnica AS-IS | `docs/architecture/technical-guide-as-is.md` (Seccion 5.3.3) | Descripcion original del servicio |
| Propuesta migracion v3 | `docs/architecture/migration-proposal-v3.md` | Destino: ux-payments |
| Patrones comunes | `docs/architecture/technical-guide-as-is.md` (Seccion 7) | Foundation lib, timeouts, Redis |
| Hallazgos criticos | `docs/architecture/technical-guide-as-is.md` (Seccion 8) | Deuda tecnica ecosistema |

### 12.2 Servicios Relacionados

| Servicio | Relacion | Doc |
|----------|----------|-----|
| us-ux-payment-toh | Upstream (BFF que invoca este dominio) | `docs/architecture/repos/ux/us-ux-payment-toh.md` |
| us-domain-details-toh | Par (otro servicio de dominio) | `docs/architecture/repos/domain/us-domain-details-toh.md` |
| us-ext-foh | Referencia (adaptador legacy, eliminado en v3) | `docs/architecture/technical-guide-as-is.md` (5.4.1) |

### 12.3 Librerias

| Libreria | Version | Referencia |
|----------|---------|------------|
| foundation-toh-spring-boot-httpclient | 3.18.10 | Usado por 7 servicios |
| foh-response-validator | 3.18.10 | Usado por 4 servicios |
| tunki-common | 1.5.0 | Usado por 2 servicios |

### 12.4 APIs Externas

| API | Base URL (QAS) | Endpoints |
|-----|----------------|-----------|
| FOH Pasarela de Pagos | `https://apis.tarjetaoh.com.pe/qas/pasarelapagos/v1/` | detalle-pago, pago-ahorramas, pago-ohpay, token-pago, constancia-pago |
| Web View Pago Anticipado | `http://qas-enlinea.bolsadetrabajooh.pe/tarjeta-credito/pagar/pago-anticipado` | Redireccion para pagos que requieren web view |

---

> **Nota final:** Este servicio es el candidato mas critico para la implementacion de idempotency key y distributed lock en v3. Sin estas protecciones, el flujo de pago actual tiene riesgo real de cobro doble en escenarios de retry de red o requests concurrentes. La migracion a ux-payments debe priorizar estos patrones antes de cualquier otra mejora.
