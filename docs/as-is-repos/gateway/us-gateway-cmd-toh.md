# us-gateway-cmd-toh-apigee-private -- Documentacion Tecnica

> **Ultima actualizacion:** 2026-03-09
> **Version del documento:** 1.0
> **Fuentes:** Analisis directo del codigo fuente + technical-guide-as-is.md (Secciones 5.2.2, 7, 8)

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **Nombre** | `us-gateway-cmd-toh-apigee-private` |
| **artifactId** | `us-gateway-cmd-toh-apigee-private` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Version** | 1.0.0 |
| **Spring Boot** | 3.5.8 |
| **Java** | 21 |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Virtual Threads** | Habilitado (`spring.threads.virtual.enabled: true`) |
| **Circuit Breaker** | No implementado |
| **Base Package** | `pe.indigital.tunki.gateway` |
| **Clase Principal** | `MainApplication` (`@SpringBootApplication`, `@EnableAspectJAutoProxy`) |
| **Capa** | Gateway (intermedia entre UX y FOH) |
| **Estado v3** | **ELIMINADO** -- La logica se distribuye en 7 microservicios especializados |

---

## 2. Proposito

### 2.1 Funcion Principal

`us-gateway-cmd-toh-apigee-private` es el **gateway de comandos (escritura) principal** del ecosistema Tarjeta OH. Su funcion es actuar como **capa proxy de traduccion** entre el servicio UX de comandos (`us-ux-cmd-toh-apigee`) y la API de Financiera OH (FOH).

### 2.2 Responsabilidades

- **Traduccion de requests:** Recibe peticiones estructuradas del UX layer, las transforma al formato esperado por la API de FOH, ejecuta la operacion y devuelve la respuesta transformada al formato del dominio interno.
- **Firma JWT:** Ofusca datos sensibles (como `otpId`) mediante firma JWT con clave privada RSA antes de enviarlos a FOH.
- **Validacion de respuestas FOH:** Mediante AOP (`@FohResponseValidate`), valida los codigos de respuesta de FOH y traduce errores a excepciones de negocio.
- **Propagacion de headers:** Extrae headers de la peticion entrante (X-User-Id, X-Auth-FOH, X-Platform, etc.) y los propaga a FOH con las transformaciones necesarias.
- **Endpoints v0 legacy:** Mantiene endpoints "raw" que hacen passthrough directo a FOH sin transformacion de datos.

### 2.3 Alcance de Negocio

Es el **puente de escritura** para TODOS los flujos transaccionales de la tarjeta de credito SIP. Cada feature que implica mutacion de datos pasa por este gateway. Cubre las siguientes operaciones:

| Dominio | Operaciones |
|---------|-------------|
| **Pagos** | Pago OhPay, Pago Ahorramas, Notificacion pago debito |
| **Cuotas** | Confirmacion plan cuotas, Simulacion plan cuotas |
| **Credito Efectivo** | Solicitud credito efectivo, Simulacion credito |
| **Disposicion Efectivo** | Solicitud disposicion (MaxiCash/Disef), Simulacion disposicion |
| **Diferimiento** | Reprogramacion de deuda |
| **Linea de Credito** | Solicitud incremento linea |
| **Tarjeta** | Bloqueo tarjeta, Asociacion tarjeta, Configuracion botones |
| **Informacion** | Envio PDF estado de cuenta |
| **Cuenta Bancaria** | Validacion cuenta ahorro |

---

## 3. Arquitectura Interna

### 3.1 Arbol de Paquetes

```
pe.indigital.tunki.gateway/
|-- MainApplication.java
|-- config/
|   |-- aop/
|   |   |-- FohResponseValidate.java          # Anotacion custom para validacion AOP
|   |   |-- FohResponseValidateAspect.java     # Aspecto que intercepta respuestas FOH
|   |-- foundation/
|   |   |-- FoundationConfig.java              # Config: HttpExecutor, SipCardExecutor, ObfuscateJWT
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java      # MDC logging con headers de request
|   |-- web/
|       |-- ApplicationConfig.java             # ComponentScan pe.indigital.tunki.*, pe.indigital.agora.*
|       |-- CustomJsonSerializable.java        # Serializacion JSON custom
|       |-- WebConfig.java                     # Registro del interceptor de headers
|-- controller/
|   |-- v0/                                    # 3 controllers legacy (passthrough directo)
|   |   |-- CardConfigRawController.java
|   |   |-- CardOperationRawController.java
|   |   |-- PaymentCreditCardRawController.java
|   |-- v1/                                    # 10 controllers v1 (con transformacion)
|       |-- BankAccountController.java
|       |-- CardConfigController.java
|       |-- CardOperationController.java
|       |-- CashAdvanceController.java
|       |-- CashCreditController.java
|       |-- CreditLineController.java
|       |-- DeferController.java
|       |-- InstallmentPlanController.java
|       |-- PaymentController.java
|       |-- SendingInformationController.java
|-- domain/                                    # DTOs de entrada/salida (dominio gateway)
|   |-- bank_account/
|   |-- card/
|   |-- cash_advance/
|   |-- cash_credit/
|   |-- credit_line/
|   |-- defer/
|   |-- installment_plan/
|   |-- payment/
|   |-- sending_information/
|-- repository/                                # Interfaces de integracion con FOH
|   |-- impl/                                  # 10 implementaciones usando SipCardExecutor
|   |   |-- BankAccountRepositoryImpl.java
|   |   |-- CardRepositoryImpl.java
|   |   |-- CashAdvanceRepositoryImpl.java
|   |   |-- CashCreditRepositoryImpl.java
|   |   |-- CreditLineRepositoryImpl.java
|   |   |-- DeferRepositoryImpl.java
|   |   |-- InstallmentPlanRepositoryImpl.java
|   |   |-- PaymentRepositoryImpl.java
|   |   |-- SendingInformationRepositoryImpl.java
|   |   |-- V0RepositoryImpl.java
|   |-- domain/                                # DTOs de request/response hacia FOH
|       |-- base/                              # DataRequestEncrypt, JwtRequestEncrypt
|       |-- bank_account/
|       |-- card/
|       |-- cash_advance/
|       |-- cash_credit/
|       |-- credit_line/
|       |-- defer/
|       |-- installment_plan/
|       |-- payment/
|       |-- sending_information/
|-- services/                                  # Interfaces de servicio
|   |-- impl/                                  # 9 implementaciones de servicio
|   |   |-- BankAccountServiceImpl.java
|   |   |-- CardServiceImpl.java
|   |   |-- CashAdvanceServiceImpl.java
|   |   |-- CashCreditServiceImpl.java
|   |   |-- CreditLineServiceImpl.java
|   |   |-- DeferServiceImpl.java
|   |   |-- InstallmentPlanServiceImpl.java
|   |   |-- PaymentServiceImpl.java
|   |   |-- SendingInformationServiceImpl.java
|   |-- parser/                                # 9 clases de mapeo Request/Response
|       |-- BankAccountParser.java
|       |-- CardParser.java
|       |-- CashAdvanceParser.java
|       |-- CashCreditParser.java
|       |-- CreditLineParser.java
|       |-- DeferParser.java
|       |-- InstallmentPlanParser.java
|       |-- PaymentParser.java
|       |-- SendingInformationParser.java
|-- utils/
    |-- BuildRequest.java                      # Construye SipCardHttpRequest con headers FOH
    |-- Constants.java
    |-- DateUtils.java
    |-- FohSuccessResponseValidator.java       # Validador de respuestas exitosas FOH
    |-- HeaderConstants.java                   # Constantes de headers HTTP
    |-- InternalHeadersValues.java
    |-- RequestContextUtil.java
    |-- RequestHeadersEnum.java                # Enum de headers con mapping a MDC
    |-- messages/
        |-- FohMessageFlowPrefix.java          # Enum de prefijos para mensajes FOH
        |-- FohMessageSource.java              # Resolucion de mensajes por codigo FOH
```

### 3.2 Metricas de Codigo

| Metrica | Cantidad |
|---------|----------|
| **Archivos Java totales** | ~162 |
| **Controllers v1** | 10 |
| **Controllers v0 (legacy)** | 3 |
| **Total Controllers** | 13 |
| **Service interfaces** | 9 |
| **Service implementations** | 9 |
| **Repository interfaces** | 10 |
| **Repository implementations** | 10 |
| **Parser classes** | 9 |
| **Config classes** | 6 |
| **Utility classes** | 10 |
| **Domain DTOs** | ~75 (request/response en domain/ y repository/domain/) |

---

## 4. Diagrama de Flujo

### 4.1 Flujo General (v1 -- con transformacion)

```mermaid
sequenceDiagram
    participant UX as us-ux-cmd-toh-apigee
    participant GW as us-gateway-cmd-toh<br/>(ESTE SERVICIO)
    participant AUTH as us-gateway-auth-foh
    participant FOH as API Financiera OH

    UX->>GW: POST /gateway/v1/ctoh/{operacion}<br/>Headers: X-Auth-FOH, X-User-Id, ...

    Note over GW: RequestHeaderInterceptor<br/>Propaga headers a MDC

    Note over GW: Controller v1<br/>Valida @Valid request

    Note over GW: ServiceImpl<br/>Parser: transforma DTO gateway -> DTO FOH

    opt Operaciones con datos sensibles
        Note over GW: ObfuscateJWT.execute()<br/>Firma JWT con RSA private key
    end

    GW->>GW: BuildRequest.execute()<br/>Construye SipCardHttpRequest<br/>+ Headers FOH (codigo-canal, x-api-key, Authorization)

    GW->>AUTH: Obtiene token OAuth2<br/>(auto-auth via Foundation lib, cache Redis 250s)
    AUTH-->>GW: Token OAuth2

    GW->>FOH: POST /[api-foh]/v[N]/[operacion]<br/>Headers: Authorization Bearer, codigo-canal: 14
    FOH-->>GW: Response FOH (codigo, mensaje, data)

    opt @FohResponseValidate (AOP)
        Note over GW: FohResponseValidateAspect<br/>Valida codigo: -1/999 -> 500, >=1 -> 422
    end

    Note over GW: Parser: transforma response FOH -> response gateway

    GW-->>UX: Response transformado
```

### 4.2 Flujo Legacy (v0 -- passthrough)

```mermaid
sequenceDiagram
    participant UX as us-ux-cmd-toh-apigee
    participant GW as us-gateway-cmd-toh<br/>(ESTE SERVICIO)
    participant FOH as API Financiera OH

    UX->>GW: POST /gateway/c-toh/v0/{operacion}<br/>Request en formato FOH directo

    Note over GW: Controller v0<br/>NO transformacion, NO parser

    GW->>GW: BuildRequest.execute()
    GW->>FOH: POST /[api-foh]/v[N]/[operacion]<br/>Body: passthrough directo
    FOH-->>GW: Response FOH raw
    GW-->>UX: Response FOH raw (Object)
```

### 4.3 Contexto en la Arquitectura AS-IS

```mermaid
graph LR
    APP[App SIP] --> APIGEE[Apigee Gateway]
    APIGEE --> UX_CMD[us-ux-cmd-toh-apigee]
    UX_CMD --> GW_CMD[us-gateway-cmd-toh<br/>ESTE SERVICIO]
    GW_CMD --> AUTH[us-gateway-auth-foh]
    GW_CMD --> FOH[API Financiera OH]

    style GW_CMD fill:#ff6b6b,stroke:#e03131,color:#fff
    style FOH fill:#868e96,stroke:#495057,color:#fff
```

---

## 5. Endpoints REST

### 5.1 Endpoints v1 (con transformacion)

Todos los endpoints v1 son `POST` y reciben/devuelven DTOs tipados del dominio gateway.

| # | Base Path | Metodo | Path | Controller | Service | Descripcion |
|---|-----------|--------|------|------------|---------|-------------|
| 1 | `/gateway/c-toh/v1` | POST | `/payment/ahorramas` | PaymentController | PaymentService | Pago Ahorramas |
| 2 | `/gateway/c-toh/v1` | POST | `/payment/ohpay` | PaymentController | PaymentService | Pago OhPay |
| 3 | `/gateway/v1/ctoh` | POST | `/installment-plans` | InstallmentPlanController | InstallmentPlanService | Confirmar plan cuotas |
| 4 | `/gateway/v1/ctoh` | POST | `/installment-plans/simulate` | InstallmentPlanController | InstallmentPlanService | Simular plan cuotas |
| 5 | `/gateway/v1/ctoh` | POST | `/cash-credit` | CashCreditController | CashCreditService | Solicitar credito efectivo |
| 6 | `/gateway/v1/ctoh` | POST | `/cash-credit/simulation` | CashCreditController | CashCreditService | Simular credito efectivo |
| 7 | `/gateway/v1/ctoh` | POST | `/cash-advance` | CashAdvanceController | CashAdvanceService | Solicitar disposicion efectivo |
| 8 | `/gateway/v1/ctoh` | POST | `/cash-advance/simulation` | CashAdvanceController | CashAdvanceService | Simular disposicion efectivo |
| 9 | `/gateway/v1/c-toh/defer` | POST | `/reschedule` | DeferController | DeferService | Reprogramacion deuda |
| 10 | `/gateway/v1/ctoh/credit-line` | POST | `/increase` | CreditLineController | CreditLineService | Incremento linea credito |
| 11 | `/gateway/v1/ctoh` | POST | `/block-card` | CardOperationController | CardService | Bloqueo tarjeta |
| 12 | `/gateway/v1/ctoh` | POST | `/associate-card` | CardOperationController | CardService | Asociacion tarjeta (requiere X-Auth-FOH) |
| 13 | `/gateway/v1/ctoh` | POST | `/config` | CardConfigController | CardService | Config botones tarjeta |
| 14 | `/gateway/v1/ctoh` | POST | `/{statementId}/send-pdf` | SendingInformationController | SendingInformationService | Envio PDF EECC |
| 15 | `/gateway/v1/c-toh/bank-account` | POST | `/validate` | BankAccountController | BankAccountService | Validar cuenta ahorro |

> **Nota sobre base paths inconsistentes:** Existen 4 variantes de base path en los controllers v1: `/gateway/c-toh/v1`, `/gateway/v1/ctoh`, `/gateway/v1/c-toh/defer`, `/gateway/v1/ctoh/credit-line`. Esta inconsistencia es deuda tecnica.

### 5.2 Endpoints v0 (legacy passthrough)

Los endpoints v0 envian el request directamente a FOH sin transformacion. Retornan `Object` o DTOs raw.

| # | Base Path | Metodo | Path | Controller | Descripcion |
|---|-----------|--------|------|------------|-------------|
| 16 | `/gateway/c-toh/v0` | POST | `/payment/ahorramas` | PaymentCreditCardRawController | Pago Ahorramas (raw) |
| 17 | `/gateway/c-toh/v0` | POST | `/payment/ohpay` | PaymentCreditCardRawController | Pago OhPay (raw) |
| 18 | `/gateway/c-toh/v0` | POST | `/block-card` | CardOperationRawController | Bloqueo tarjeta (raw) |
| 19 | `/gateway/c-toh/v0` | POST | `/associate-card` | CardOperationRawController | Asociacion tarjeta (raw) |
| 20 | `/gateway/c-toh/v0` | POST | `/config` | CardConfigRawController | Config tarjeta (raw) |

### 5.3 Mapeo Gateway Endpoint a FOH Endpoint

| Gateway Endpoint | FOH API Path | Dominio FOH |
|------------------|--------------|-------------|
| `/payment/ahorramas` | `/pasarelapagos/v1/pago-ahorramas` | Pasarela de pagos |
| `/payment/ohpay` | `/pasarelapagos/v1/pago-ohpay` | Pasarela de pagos |
| Notificacion debito | `/pasarelapagos/v1/notificacionPagoDebito` | Pasarela de pagos |
| `/installment-plans` | `/pasecuotas/v1/solicitar` | Pase a cuotas |
| `/installment-plans/simulate` | `/pasecuotas/v1/simular` | Pase a cuotas |
| `/cash-credit` | `/creditoefectivo/v4/solicitud` | Credito efectivo |
| `/cash-credit/simulation` | `/creditoefectivo/v4/simular` | Credito efectivo |
| `/cash-advance` | `/disef/v1/solicitar` | Disposicion efectivo |
| `/cash-advance/simulation` | `/disef/v1/simulacionCuotas` | Disposicion efectivo |
| `/defer/reschedule` | `/reprodeuda/v2/reprogramacion` | Reprogramacion deuda |
| `/credit-line/increase` | `/lineacredito/v1/lineaCredito/solicitud` | Linea de credito |
| `/block-card` | `/tarjetas/v1/asociarTarjeta/bloquearTarjetaExistente` | Tarjetas |
| `/associate-card` | `/tarjetas/v1/asociarTarjeta/asociarTarjetaInnominadaTitular` | Tarjetas |
| `/config` | `/tarjetas/v1/configuracion/configurarBotones` | Tarjetas |
| `/{statementId}/send-pdf` | `/cuentas/v1/eecc/envioReportePdfEecc/{statementId}` | Cuentas (GET) |
| `/bank-account/validate` | `/cuentas/v1/validarCuentaAhorro` | Cuentas |

---

## 6. Dependencias Maven

### 6.1 Dependencias Spring Boot

| Dependencia | Proposito |
|-------------|-----------|
| `spring-boot-starter-web` | Servidor web embebido (Tomcat), MVC |
| `spring-boot-starter-actuator` | Health check, metricas, info |
| `spring-boot-starter-aop` | Soporte AspectJ para `@FohResponseValidate` |
| `spring-boot-starter-validation` | Bean Validation (Jakarta) |

### 6.2 Dependencias Internas (Ecosystem TOH)

| Dependencia | GroupId | Version | Proposito |
|-------------|---------|---------|-----------|
| `foundation-toh-spring-boot-httpclient` | `pe.indigital.toh.spring.utils` | 3.18.9 | SipCardExecutor, HttpExecutor, auto-auth FOH, Postman mock |
| `exception-handler` | `pe.indigital.toh.spring.utils` | 3.18.9 | Manejo centralizado de excepciones (modo SIMPLE) |
| `obfuscate` | `pe.indigital.toh.foundation` | 3.3.1 | ObfuscateJWT: firma JWT con RSA para datos sensibles |
| `tunki-common` | `pe.indigital.tunki.common` | 1.5.0 | Solo usado para logback.xml (candidato a eliminacion) |

### 6.3 Dependencias Externas

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `lombok` | 1.18.30 | Reduccion de boilerplate (getters, constructors, builders) |
| `logstash-logback-encoder` | 7.4 | Formato JSON para logs (integracion ELK/logging) |
| `guava` | 33.5.0-jre | Utilidades Google (uso cuestionable, posible eliminacion) |

### 6.4 Dependencias de Pruebas

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `spring-boot-starter-test` | 3.2.5 | Framework de testing Spring |
| `mockito-inline` | 2.28.2 | Mocking de clases finales/estaticas |

### 6.5 Plugins de Build

| Plugin | Version | Proposito |
|--------|---------|-----------|
| `spring-boot-maven-plugin` | (parent) | Empaquetado ejecutable |
| `maven-resources-plugin` | 3.3.1 | Procesamiento de recursos |
| `jacoco-maven-plugin` | 0.8.11 | Cobertura de codigo (excluye: MainApplication, utils, config, domain) |

### 6.6 Repositorios Maven

- **Azure DevOps:** `BackendArtifactsInDigitalpePro@Local` para artefactos internos del ecosistema.

---

## 7. Integraciones

### 7.1 Upstream (quien llama a este servicio)

| Servicio | Protocolo | Descripcion |
|----------|-----------|-------------|
| `us-ux-cmd-toh-apigee` | HTTP/REST | UX de comandos. Envia peticiones de escritura transformadas |
| GCP Pub/Sub (indirecto) | Pub/Sub | Notificacion pago debito (`toh-debit-payment-notification-subscription`) |

### 7.2 Downstream (a quien llama este servicio)

| Servicio | URL Base | Protocolo | Proposito |
|----------|----------|-----------|-----------|
| **API Financiera OH (FOH)** | `https://apis-saas-qas.financieraoh.local/` | HTTPS | Destino principal de todas las operaciones de comando |
| `us-gateway-auth-foh` | `http://us-gateway-auth-foh-service:8080` | HTTP (K8s) | Obtencion de token OAuth2 (via Foundation lib, auto-auth) |
| `us-core-customer-service` | `http://us-core-customer-service:8080` | HTTP (K8s) | Resolucion de customer ID (via Foundation lib) |

### 7.3 Autenticacion con FOH

| Parametro | Valor |
|-----------|-------|
| **client-id** | `947778b9-407e-3d17-b9dc-00044b2b8976` (env: `CLIENT_TOH`) |
| **channel-code** | `14` |
| **Authorization** | `Bearer {token_de_X-Auth-FOH_header}` |
| **Token OAuth2** | Obtenido automaticamente via Foundation lib, cache Redis TTL 250s |

### 7.4 Headers Propagados a FOH

El servicio extrae headers del request entrante y los propaga a FOH con transformaciones:

| Header Entrante | Header FOH | Proposito |
|-----------------|------------|-----------|
| `X-Auth-FOH` | `Authorization: Bearer {value}` | Token de autenticacion FOH |
| `X-User-Id` | `X-User-Id` + `userId` en SipCardHttpRequest | Identificador de usuario |
| `X-Platform` | `X-Plataform` (nota: typo en FOH) | Plataforma del dispositivo |
| `X-App-Version` | `X-Version` | Version de la app |
| `X-Transactional-Id` | `X-Transactional-Id` | ID transaccional para trazabilidad |
| `X-Device-Id` | `X-Device-Id` | Identificador de dispositivo |
| `X-Device-UUID` | `X-Device-UUID` | UUID del dispositivo |
| `X-Device-Ip` | `X-Device-Ip` | IP del dispositivo |
| `X-Application` | `X-Application` | Identificador de aplicacion |
| -- (fijo) | `codigo-canal: 14` | Canal SIP fijo |
| -- (fijo) | `x-api-key: {client-id}` | API key de cliente |
| -- (fijo) | `Content-Type: application/json` | Tipo de contenido |

### 7.5 Configuracion de Timeouts

| Tipo | Valor | Fuente |
|------|-------|--------|
| **Foundation HTTP Client TTL** | **15 segundos** | `foundation.httpclient.ttl` |
| **Connect/Read/Write a FOH** | **100s / 100s / 100s** (heredado de Foundation defaults) | Implicito |

> **CRITICO:** El TTL de Foundation es 15s, pero los timeouts de bajo nivel de conexion/lectura/escritura heredan los defaults de 100s de la configuracion JDK/Foundation. Un request lento a FOH puede bloquear un virtual thread hasta 100 segundos.

---

## 8. Configuracion

### 8.1 application.yml Completo

| Propiedad | Valor Default | Env Variable | Descripcion |
|-----------|---------------|--------------|-------------|
| `spring.application.name` | `us-gateway-cmd-toh-apigee-private` | -- | Nombre del servicio |
| `spring.profiles.active` | -- | `APP_ENVIRONMENT` | Perfil activo (dev, qa, prod) |
| `spring.threads.virtual.enabled` | `true` | -- | Habilita Virtual Threads (Java 21) |
| `server.port` | `8080` | `APP_PORT` | Puerto del servidor |
| `services-api.gateway.foh.base-url` | `https://apis-saas-qas.financieraoh.local/` | `FOH_URL` | URL base API FOH |
| `services-api.gateway.foh.client-id` | `947778b9-...` | `CLIENT_TOH` | Client ID para FOH |
| `services-api.gateway.foh.channel-code` | `14` | -- | Codigo de canal SIP |
| `services-api.gateway.auth.base-url` | `http://us-gateway-auth-foh-service:8080` | -- | URL servicio auth FOH |
| `izipay-toh.user` | -- | `IZIPAY_TOH_USER` | Usuario iZipay para pagos |
| `jwt.private-key` | RSA key (default para dev) | `JWT_PRIVATE_KEY` | Clave privada RSA para firma JWT |
| `jwt.sanitize` | `false` | `JWT_SANITIZE_KEY` | Sanitizar clave PEM |
| `foundation.httpclient.ttl` | `15` | `HTTP_CLIENT_TTL` | TTL HTTP client en segundos |
| `toh.exception-handler.response-type` | `SIMPLE` | -- | Tipo de respuesta de errores |
| `cash-credit.max-financial-protection-amount` | `4000` | `CASH_CREDIT_MAX_FINANCIAL_PROTECTION_AMOUNT` | Monto maximo proteccion financiera |
| `logging.level.ROOT` | `INFO` | -- | Nivel de logging |

### 8.2 Actuator Endpoints

```yaml
management:
    endpoints:
        web:
            exposure:
                include: health, info, metrics
```

Solo se exponen 3 endpoints de Actuator: health, info y metrics.

### 8.3 Postman Mock Server

Configuracion para ambiente de desarrollo/QA que permite simular respuestas de FOH:

| Propiedad | Descripcion |
|-----------|-------------|
| `toh-foundation.httpclient.postman.enabled` | Habilitado via env var (default: false) |
| `toh-foundation.httpclient.postman.whitelist-environments` | `dev, qa, local` |
| `toh-foundation.httpclient.postman.chain-mock-apps.core-bank-api` | Mock de API FOH |

---

## 9. Patrones Tecnicos

### 9.1 Foundation Library (`foundation-toh-spring-boot-httpclient`)

La libreria Foundation es el componente central para la comunicacion con FOH. Provee:

**SipCardExecutor Pattern:**
```
Controller -> ServiceImpl -> RepositoryImpl -> BuildRequest.execute() -> SipCardHttpRequest -> SipCardExecutor.execute() -> FOH
```

- `BuildRequest` construye un `SipCardHttpRequest` con: baseUrl, path, method, body, userId, headers (propagados + fijos).
- `SipCardExecutor` ejecuta la peticion HTTP hacia FOH con autenticacion automatica.
- Auto-auth: obtiene token OAuth2 de `us-gateway-auth-foh`, lo cachea en Redis (TTL: 250s).
- Customer resolution: resuelve customer ID via `us-core-customer-service`.
- HTTP Client: creado con `Factory.createHttpClientWithSsl(ttl=15, ignoreSSL=true)`.

**Configuracion en FoundationConfig:**
```java
@Bean
public HttpExecutor httpExecutor(PostmanSipCardHttpClientInterceptor interceptor) {
    var httpClient = Factory.createHttpClientWithSsl(httpClientTTL, true);
    HttpExecutor httpExecutor = new HttpExecutor(httpClient);
    httpExecutor.addRequestInterceptor(interceptor);
    return httpExecutor;
}
```

### 9.2 Exception Handler (Modo SIMPLE)

El exception handler esta configurado en modo **SIMPLE** (no UX):

```yaml
toh:
    exception-handler:
        response-type: SIMPLE
```

**Diferencia con modo UX:**
- **UX mode:** Respuesta formateada para frontend con campos estandarizados (`status`, `message`, `code`).
- **SIMPLE mode:** Respuesta simple para consumo interno entre microservicios. Solo el UX layer debe formatear para frontend.

**Respuesta por defecto ante errores no controlados:**
- Mensaje sanitizado: "Algo inesperado ocurrio. Estamos trabajando para solucionarlo."

### 9.3 ObfuscateJWT (Firma RSA)

Usado para ofuscar datos sensibles antes de enviarlos a FOH:

```java
@Bean
public ObfuscateJWT obfuscateJWT() {
    return ObfuscateJWT.builder()
            .privateKeyBase64(privateKeyBase64)
            .sanitizePem(sanitizePem)
            .build();
}
```

**Operaciones que usan ObfuscateJWT:**
| Operacion | Datos ofuscados | Servicio |
|-----------|-----------------|----------|
| Cash Credit (solicitud) | Request completo -> `DataRequestEncrypt.data` | CashCreditServiceImpl |
| Cash Advance (solicitud) | Request completo -> `JwtRequestEncrypt` | CashAdvanceServiceImpl |
| Associate Card | `otpId` -> JWT string | CardServiceImpl |
| Card Config | `otpId` -> JWT string | CardServiceImpl |
| Credit Line Increase | Request completo -> `LineIncreaseRequestEncrypt` | CreditLineServiceImpl |

**Flujo de encriptacion:**
```
Request DTO -> obfuscateJWT.execute(data) -> JWT String -> DataRequestEncrypt/JwtRequestEncrypt -> FOH
```

### 9.4 FohResponseValidate (Validacion AOP)

Aspecto AOP que valida automaticamente las respuestas de FOH en repositories anotados:

```java
@Target({ ElementType.METHOD, ElementType.TYPE })
@Retention(RetentionPolicy.RUNTIME)
public @interface FohResponseValidate {
    FohMessageFlowPrefix messageFlowPrefix() default FohMessageFlowPrefix.NO_CODE;
}
```

**Repositories con @FohResponseValidate:**
- `CashCreditRepositoryImpl` (sin prefijo especifico)
- `CreditLineRepositoryImpl` (con `FohMessageFlowPrefix.INCREASE_CREDIT_LINE`)
- `CardRepositoryImpl` (sin prefijo especifico)

**Logica de validacion (`FohSuccessResponseValidator`):**
1. Convierte la respuesta FOH a `Map<String, Object>`.
2. Extrae campos `codigo` y `mensaje`.
3. Si `codigo == -1` o `codigo == 999`: lanza `BusinessException(500)`.
4. Si `codigo >= 1`: lanza `BusinessException(422)` con codigo y mensaje.
5. Si `messageFlowPrefix` esta configurado: resuelve mensaje customizado via `FohMessageSource`.

### 9.5 Request Header Interceptor

Interceptor que propaga headers HTTP al MDC de SLF4J para logging estructurado:

```java
public class RequestHeaderInterceptor implements HandlerInterceptor {
    private final List<String> excludedPaths = List.of(
        "/pasarelapagos/v1/notificacionPagoDebito",
        "/gateway/auth-foh"
    );
    // ...
    Stream.of(RequestHeadersEnum.values()).forEach(h -> {
        String value = request.getHeader(h.getHeaderName());
        if (value != null) MDC.put(h.getLogKey(), value);
    });
}
```

**Headers trackeados en MDC:**
`transactionId`, `accessToken`, `authFoh`, `userId`, `roleCode`, `application`, `platform`, `deviceId`, `deviceUuid`, `deviceIp`, `appVersion`, `model`, `appConfig`.

### 9.6 Patron Service-Parser-Repository

Cada dominio sigue un patron de 3 capas consistente:

```
Controller -> Service (interface)
                |-> ServiceImpl (orquestacion)
                    |-> Parser (transformacion DTO gateway <-> DTO FOH)
                    |-> Repository (interface)
                        |-> RepositoryImpl (SipCardExecutor + BuildRequest)
```

**Ejemplo (Pagos):**
1. `PaymentController.payWithAhorramas(PaymentCreditCardAgoraRequest)`
2. `PaymentServiceImpl.payWithAhorramas()` -> `PaymentParser.toAhorramasFohRequest()` -> `PaymentRepository.payWithAhorramas(AhorramasFohRequest)` -> `PaymentParser.toPaymentResponse()`
3. `PaymentRepositoryImpl` -> `BuildRequest.execute("/pasarelapagos/v1/pago-ahorramas", "POST", request)` -> `SipCardExecutor.execute()`

---

## 10. Mapeo v3 -- ELIMINADO

### 10.1 Destino en v3

En la arquitectura v3, **este servicio se elimina completamente**. La capa gateway intermediaria desaparece porque cada microservicio integra directamente con los core services que necesita, sin pasar por un proxy.

### 10.2 Distribucion de Logica por MS v3

| Endpoints de este Gateway | MS v3 Destino | Scope v3 |
|---------------------------|---------------|----------|
| `/payment/ohpay`, `/payment/ahorramas` | **ux-payments** | Negocio |
| `/installment-plans`, `/installment-plans/simulate` | **ux-installments** | Negocio |
| `/cash-credit`, `/cash-credit/simulation` | **ux-cash-credit** | Sub-Producto |
| `/cash-advance`, `/cash-advance/simulation` | **ux-maxicash** | Sub-Producto |
| `/defer/reschedule` | **ux-defer** | Sub-Producto |
| `/credit-line/increase` | **ux-credit-line** | Sub-Producto |
| `/block-card`, `/associate-card` | **ux-activation** | Negocio |
| `/config` | **ux-card-config** | Producto |
| `/{statementId}/send-pdf` | **ux-eecc** | Producto |
| `/bank-account/validate` | **ux-payments** | Negocio |

### 10.3 Que se Reutiliza en v3

| Componente | Reutilizacion |
|------------|---------------|
| **Logica de parsers** | Se migra directamente a cada MS v3 correspondiente |
| **Mapeo de FOH endpoints** | Cada MS integra directamente con el FOH path que necesita |
| **ObfuscateJWT** | Se integra como dependencia directa en cada MS que lo necesite |
| **FohResponseValidate** | Se puede reutilizar como aspecto compartido o internalizar |
| **BuildRequest pattern** | Reemplazado por integracion directa con core services |
| **Endpoints v0** | **Deprecados**, no se migran a v3 |

### 10.4 Que se Elimina en v3

| Componente | Razon de Eliminacion |
|------------|---------------------|
| **Todo el servicio** | La capa gateway proxy es innecesaria cuando cada MS integra directamente |
| **SipCardExecutor** | Reemplazado por llamadas directas a core services con WebClient/RestClient |
| **Foundation auth (Redis 250s)** | Reemplazado por mecanismo de auth nativo de cada MS |
| **Endpoints v0** | Legacy, no hay razon para mantener passthrough en v3 |
| **Header mapping complejo** | Cada MS maneja sus propios headers sin traduccion |

---

## 11. Deuda Tecnica

### 11.1 Hallazgos Criticos

| # | Hallazgo | Severidad | Impacto | Recomendacion |
|---|----------|-----------|---------|---------------|
| 1 | **Timeouts de 100s en integracion FOH** | CRITICA | Un request lento a FOH bloquea recursos hasta 100 segundos. Sin circuit breaker, puede causar cascading failures en toda la cadena | Implementar per-endpoint @EndpointTimeout (3s/5s/10s/15s) segun criticidad |
| 2 | **Sin circuit breaker** | CRITICA | No hay proteccion contra fallos de FOH. Si FOH esta lento o caido, este servicio tambien se degrada completamente | Agregar Resilience4j CircuitBreaker por dominio (pagos, cuotas, etc.) |
| 3 | **Gateway proxy agrega hop innecesario** | ALTA | Cada operacion de escritura tiene una latencia adicional de ~10-30ms por el salto UX -> Gateway -> FOH en lugar de UX -> FOH directo | **Eliminado en v3** -- cada MS integra directamente |
| 4 | **Base paths inconsistentes** | MEDIA | 4 variantes de base path en los controllers v1: `/gateway/c-toh/v1`, `/gateway/v1/ctoh`, `/gateway/v1/c-toh/defer`, `/gateway/v1/ctoh/credit-line` | Estandarizar a un unico patron (no aplica si se elimina en v3) |
| 5 | **Endpoints v0 duplican logica** | MEDIA | Los v0 controllers duplican endpoints de v1 sin transformacion, manteniendo dos interfaces para la misma operacion | Deprecar y eliminar v0 |
| 6 | **Clave RSA privada como default en yml** | ALTA | `jwt.private-key` tiene un valor default RSA completo en el yml. En caso de fuga del repositorio, se expone la clave de firma | Eliminar valores default de claves criptograficas; exigir siempre env vars |
| 7 | **Client ID FOH como default en yml** | MEDIA | `services-api.gateway.foh.client-id` tiene valor default hardcodeado | Mover a configuracion secreta sin defaults |
| 8 | **tunki-common solo para logback.xml** | BAJA | Dependencia completa para solo usar el logback.xml. Comentario en pom.xml lo reconoce | Extraer logback.xml e inlinear; eliminar dependencia |
| 9 | **Guava posiblemente innecesaria** | BAJA | Comentario en pom.xml cuestiona su uso. Version 33.5.0-jre incluida sin uso claro | Verificar si se usa; eliminar si no |
| 10 | **@CrossOrigin(origins = "*") en algunos controllers** | MEDIA | `InstallmentPlanController`, `CardConfigController`, `SendingInformationController` permiten CORS desde cualquier origen | Este es un servicio interno (apigee-private), CORS no deberia ser necesario |
| 11 | **Mezcla de javax.validation y jakarta.validation** | BAJA | Algunos controllers usan `javax.validation.Valid` y otros `jakarta.validation.Valid` | Migrar todo a `jakarta.validation` (Java 21 / Spring Boot 3.x) |
| 12 | **spring-boot-starter-test en version fija 3.2.5** | BAJA | El starter de test esta fijado a 3.2.5 mientras el parent es 3.5.8 | Alinear versiones o eliminar version explicita |
| 13 | **Jacoco excluye utils, config, domain** | BAJA | Las exclusiones de Jacoco dejan sin cobertura la logica de utilidades y configuracion | Evaluar si BuildRequest y FohSuccessResponseValidator merecen cobertura |

### 11.2 Resumen de Riesgo

```
CRITICO:  2 hallazgos (timeouts 100s, sin circuit breaker)
ALTO:     2 hallazgos (hop innecesario, credenciales en yml)
MEDIO:    4 hallazgos (base paths, v0 duplicados, CORS, javax/jakarta)
BAJO:     5 hallazgos (dependencias innecesarias, versiones, Jacoco)
```

### 11.3 Impacto en la Migracion v3

La eliminacion de este servicio en v3 resuelve automaticamente los hallazgos #1, #2, #3, #4, #5 y #10. Los hallazgos de credenciales (#6, #7) deben abordarse en los nuevos MS v3 desde el inicio. Los patrones reutilizables (parsers, ObfuscateJWT, FohResponseValidate) deben migrarse sin arrastrar la deuda tecnica.

---

## 12. Referencias

### 12.1 Documentacion Relacionada

| Documento | Ubicacion | Relevancia |
|-----------|-----------|------------|
| Technical Guide AS-IS | `docs/architecture/technical-guide-as-is.md` (Seccion 5.2.2) | Descripcion original del servicio |
| Patrones Comunes | `docs/architecture/technical-guide-as-is.md` (Seccion 7) | Foundation lib, Exception Handler, Timeouts |
| Hallazgos Criticos | `docs/architecture/technical-guide-as-is.md` (Seccion 8) | Deuda tecnica del ecosistema |
| Migration Proposal v3 | `docs/architecture/migration-proposal-v3.md` | Eliminacion del servicio y distribucion |
| us-gateway-auth-foh | `docs/architecture/repos/gateway/us-gateway-auth-foh.md` | Servicio de autenticacion FOH dependiente |

### 12.2 Codigo Fuente

| Componente | Ruta |
|------------|------|
| **Repositorio** | `us-gateway-cmd-toh-apigee-private/` |
| **pom.xml** | `us-gateway-cmd-toh-apigee-private/pom.xml` |
| **application.yml** | `us-gateway-cmd-toh-apigee-private/src/main/resources/application.yml` |
| **Controllers** | `us-gateway-cmd-toh-apigee-private/src/main/java/pe/indigital/tunki/gateway/controller/` |
| **Services** | `us-gateway-cmd-toh-apigee-private/src/main/java/pe/indigital/tunki/gateway/services/` |
| **Repositories** | `us-gateway-cmd-toh-apigee-private/src/main/java/pe/indigital/tunki/gateway/repository/` |
| **Config** | `us-gateway-cmd-toh-apigee-private/src/main/java/pe/indigital/tunki/gateway/config/` |

### 12.3 Servicios Relacionados en el Ecosistema

| Servicio | Relacion |
|----------|----------|
| `us-ux-cmd-toh-apigee` | Upstream: UX de comandos que consume este gateway |
| `us-gateway-auth-foh` | Downstream: proveedor de tokens OAuth2 para FOH |
| `us-gateway-qry-toh-apigee-private` | Par de lectura: gateway de queries (contrapart de este servicio) |
| `us-core-customer-service` | Downstream: resolucion de customer ID (via Foundation) |
| `us-ext-foh` | Indirecto: core services FOH accedidos via este gateway |
