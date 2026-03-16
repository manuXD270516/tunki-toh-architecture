# us-ux-details-toh - Documento Tecnico Completo

> **Generado:** 2026-03-09 | **Version del analisis:** basado en codigo fuente y `technical-guide-as-is.md`

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-details-toh` |
| **groupId** | `pe.indigital.tunki` |
| **version** | `1.0.0` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Base Path** | `/detail/toh/v1/card` |
| **Virtual Threads** | SI (`spring.threads.virtual.enabled: true`) |
| **Circuit Breaker** | NO |
| **Capa Arquitectonica** | UX (BFF) |
| **Perfil de ambiente** | Dinamico via `APP_ENVIRONMENT` |

---

## 2. Proposito y Contexto de Negocio

### Features SIP

Este microservicio cubre las **Features SIP #05 y #06**:

- **#05 - Datos tarjeta titular:** permite al titular ver los datos sensibles de su tarjeta de credito (numero completo, CVV2, fecha de expiracion).
- **#06 - Datos tarjeta adicionales:** permite ver datos de tarjetas adicionales vinculadas a la cuenta principal.

### Flujo de Negocio

El usuario interactua con la app movil de la siguiente manera:

1. El usuario toca "Ver datos de mi tarjeta" en la app.
2. Se valida la elegibilidad del cliente.
3. Se genera y envia un **OTP por SMS** al usuario.
4. El usuario ingresa el codigo OTP recibido.
5. El servicio valida el OTP contra `us-component-cmd-otp` con el feature code `TOH_SHOW_CARD_DATA_FLOW`.
6. Si el OTP es valido, se consultan los datos al servicio domain (`us-domain-details-toh`).
7. El servicio domain obtiene los datos encriptados de FOH, los descifra, y los re-encripta con **RSA+AES** para el cliente.
8. La app descifra los datos y los muestra **temporalmente** (TTL: 300s en domain).

### Seguridad PCI-DSS

Este es un servicio de **alta seguridad** que maneja datos PCI-DSS sensibles:

- **Numero completo de tarjeta** (PAN)
- **CVV2** (codigo de seguridad)
- **Fecha de expiracion**

Los datos **NUNCA se cachean** en ningun nivel. Requiere OTP obligatorio antes de revelar cualquier dato.

### Mapeo a v3

En la migracion v3, este servicio se mapea a **`bs-sip-toh-card-cvv-data`** dentro de la capa Producto.

---

## 3. Arquitectura Interna

### Estructura de Paquetes

```
pe.indigital.tunki.us_ux_details_toh/
|-- UsUxDetailsTohApplication.java            # Main Spring Boot Application
|-- config/
|   |-- foundation/
|   |   |-- FoundationConfig.java             # Configuracion Foundation lib (Redis, Auth, Customer, SipCardExecutor)
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java     # Interceptor MDC para trazabilidad
|   |   |-- RequestHeadersEnum.java           # Enum con 12 headers de request
|   |-- web/
|       |-- ApplicationConfig.java            # PropertySources config
|       |-- CustomJsonSerializable.java       # Deserializadores estrictos (String, Integer)
|       |-- WebConfig.java                    # Registro del interceptor de headers
|-- controller/
|   |-- CardDataController.java               # Unico controller REST (1 endpoint)
|-- domain/
|   |-- CardData.java                         # DTO de respuesta (number, expirationDate, cvv2, modality, ttl, token)
|   |-- CardDataRequest.java                  # DTO de request (otpId, otpCode, cardDigits, mainCard)
|-- repositories/
|   |-- DomainDetailsRepository.java          # Interface repositorio domain
|   |-- OtpRepository.java                    # Interface repositorio OTP
|   |-- domain/
|   |   |-- otp/
|   |       |-- OTPValidateRequest.java       # Request de validacion OTP
|   |       |-- OTPAgoraValidateResponse.java # Respuesta de validacion OTP
|   |       |-- OperationInfoValidation.java  # Tipo de operacion (featureCode)
|   |       |-- UserInfoValidation.java       # Identificador de usuario
|   |-- impl/
|       |-- DomainDetailsRepositoryImpl.java  # Implementacion: llama a domain-details-toh
|       |-- OtpRepositoryImpl.java            # Implementacion: valida OTP via component-cmd-otp
|-- services/
|   |-- CardService.java                      # Interface del servicio principal
|   |-- impl/
|       |-- CardServiceImpl.java              # Implementacion: orquesta OTP + domain
|-- utils/
    |-- BuildRequest.java                     # @Service que construye SipCardHttpRequest con headers
    |-- Constants.java                        # Constantes (VALIDATED, headers adicionales)
```

**Total:** 22 archivos Java | 1 controller | 4 clases `@Service` | 2 interfaces de repositorio | 6 DTOs

### Clases Clave y Responsabilidades

| Clase | Tipo | Responsabilidad |
|-------|------|-----------------|
| `CardDataController` | `@RestController` | Unico punto de entrada REST. Recibe `CardDataRequest` y delega a `CardService`. |
| `CardServiceImpl` | `@Service` | Orquesta el flujo: primero valida OTP, luego obtiene datos de tarjeta via domain. |
| `OtpRepositoryImpl` | `@Service` | Construye y ejecuta la llamada PUT a `us-component-cmd-otp` para validar el OTP. Obtiene `userId` del header `X-User-Id`. |
| `DomainDetailsRepositoryImpl` | `@Service` | Construye y ejecuta la llamada POST a `us-domain-details-toh` para obtener datos encriptados. |
| `BuildRequest` | `@Service` | Utility que construye `SipCardHttpRequest` con userId, URL, body, metodo HTTP, y headers adicionales (`X-Transactional-Id`, `X-App-Config`). |
| `FoundationConfig` | `@Configuration` | Configura toda la infraestructura Foundation: `HttpExecutor`, `AuthRepository`, `CustomerRepository`, `RedisClient`, `SessionService`, `SipCardExecutor`. |
| `RequestHeaderInterceptor` | `@Component` | Interceptor que extrae 12 headers del request HTTP y los inyecta en el MDC de SLF4J para trazabilidad en logs. |
| `CustomJsonSerializable` | `@JsonComponent` | Deserializadores estrictos de tipo: rechazan integers/booleans donde se esperan strings y viceversa. Previene type coercion. |

### Diagrama de Capas

```
+---------------------------------------------------+
|                    Controller                      |
|  CardDataController                                |
|  POST /detail/toh/v1/card/data                     |
+---------------------------------------------------+
                        |
                        v
+---------------------------------------------------+
|                     Service                        |
|  CardServiceImpl                                   |
|  1. Valida OTP (via OtpRepository)                 |
|  2. Obtiene card data (via DomainDetailsRepository)|
+---------------------------------------------------+
              |                        |
              v                        v
+------------------------+  +----------------------------+
|    OtpRepositoryImpl   |  | DomainDetailsRepositoryImpl|
|    PUT /otp/validate   |  | POST /domain/.../card/data |
+------------------------+  +----------------------------+
              |                        |
              v                        v
+------------------------+  +----------------------------+
| us-component-cmd-otp   |  | us-domain-details-toh      |
| :8080                  |  | :8080                      |
+------------------------+  +----------------------------+
```

---

## 4. Diagrama de Flujo en el Ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as App Movil
    participant Apigee as Apigee
    participant UX as us-ux-details-toh
    participant Foundation as Foundation Lib
    participant Redis as Redis (Jedis)
    participant GWAuth as us-gateway-auth-foh
    participant CoreCust as us-core-customer
    participant OTP as us-component-cmd-otp
    participant Domain as us-domain-details-toh

    Note over App,Domain: Flujo completo: OTP validation -> Card Data retrieval

    App->>Apigee: POST /detail/toh/v1/card/data
    Note right of App: Body: {otpId, otpCode, cardDigits, mainCard}
    Apigee->>UX: Forward request + headers

    rect rgb(255, 240, 230)
        Note over UX,CoreCust: Foundation: Auth + Customer Resolution (cada request)
        UX->>Foundation: SipCardExecutor.execute()
        Foundation->>Redis: GET foh_token
        alt Token expirado o no existe
            Foundation->>GWAuth: POST /gateway/auth-foh
            GWAuth-->>Foundation: access_token
            Foundation->>Redis: SET foh_token TTL=250s
        end
        Foundation->>CoreCust: GET customer data
        CoreCust-->>Foundation: Customer resolution OK
    end

    rect rgb(230, 245, 255)
        Note over UX,OTP: Paso 1: Validacion OTP
        UX->>OTP: PUT /otp/validate
        Note right of UX: {otpId, code, userInfo: {userId},<br/>operationInfo: {TOH_SHOW_CARD_DATA_FLOW}}
        OTP-->>UX: {result: "VALIDATED"}
    end

    rect rgb(230, 255, 230)
        Note over UX,Domain: Paso 2: Obtener datos de tarjeta
        UX->>Domain: POST /domain/detail/toh/v1/card/data
        Note right of UX: {otpId, otpCode, cardDigits, mainCard}
        Note over Domain: Domain obtiene datos de FOH,<br/>descifra y re-encripta RSA+AES
        Domain-->>UX: {number, expirationDate, cvv2, modality, ttl, token}
    end

    UX-->>Apigee: CardData response (encriptada)
    Apigee-->>App: 200 OK

    Note over App: App descifra con clave privada<br/>Muestra datos temporalmente (TTL)
```

### Flujo Alternativo: OTP Invalido

```mermaid
sequenceDiagram
    participant App as App Movil
    participant UX as us-ux-details-toh
    participant OTP as us-component-cmd-otp

    App->>UX: POST /detail/toh/v1/card/data
    UX->>OTP: PUT /otp/validate
    OTP-->>UX: {result: "FAILED"} o excepcion
    Note over UX: BusinessException:<br/>"Lo sentimos, el OTP es invalido."
    UX-->>App: Error response (sanitizado)
```

---

## 5. Endpoints REST

### Tabla de Endpoints

| Metodo | Path Completo | Controller | Metodo Java | Descripcion |
|--------|---------------|------------|-------------|-------------|
| POST | `/detail/toh/v1/card/data` | `CardDataController` | `getCardData()` | Consultar datos sensibles de tarjeta (requiere OTP valido) |

**Total endpoints:** 1

### Request DTO: `CardDataRequest`

```json
{
  "otpId": "string",       // ID del OTP generado previamente
  "otpCode": "string",     // Codigo OTP ingresado por el usuario
  "cardDigits": "string",  // Ultimos digitos de la tarjeta
  "mainCard": true          // true = tarjeta titular, false = tarjeta adicional
}
```

### Response DTO: `CardData`

```json
{
  "number": "string",         // Numero completo de tarjeta (encriptado RSA+AES)
  "expirationDate": "string", // Fecha de expiracion (encriptado)
  "cvv2": "string",           // CVV2 (encriptado)
  "modality": "string",       // Modalidad de la tarjeta
  "ttl": 300,                 // Tiempo de vida en segundos (5 min)
  "token": "string"           // Token JWT firmado por domain
}
```

### Headers Requeridos

| Header | Descripcion | Uso |
|--------|-------------|-----|
| `X-User-Id` | ID del usuario autenticado | Requerido para OTP validation y Foundation |
| `X-Transactional-Id` | ID de transaccion para trazabilidad | Propagado a servicios downstream |
| `X-App-Config` | Configuracion de la app | Propagado a servicios downstream |
| `X-Auth-FOH` | Token de autenticacion FOH | Usado por Foundation para sesion |
| `X-Role-Code` | Codigo de rol | Logging MDC |
| `X-Application` | Nombre de la aplicacion origen | Logging MDC |
| `X-Platform` | Plataforma (iOS/Android) | Logging MDC |
| `X-Device-Id` | ID del dispositivo | Logging MDC |
| `X-Device-UUID` | UUID del dispositivo | Logging MDC |
| `X-Device-Ip` | IP del dispositivo | Logging MDC |
| `X-App-Version` | Version de la app movil | Logging MDC |
| `X-Model` | Modelo del dispositivo | Logging MDC |

---

## 6. Dependencias Maven

### Dependencias Principales

| GroupId | ArtifactId | Version | Scope | Proposito |
|---------|-----------|---------|-------|-----------|
| `org.springframework.boot` | `spring-boot-starter-web` | 3.5.7 (parent) | compile | Framework web Spring MVC |
| `org.springframework.boot` | `spring-boot-starter-actuator` | 3.5.7 (parent) | compile | Health checks, metricas, info |
| `org.springframework.boot` | `spring-boot-devtools` | 3.5.7 (parent) | runtime (optional) | Hot reload en desarrollo |
| `org.springframework.boot` | `spring-boot-starter-test` | 3.5.7 (parent) | test | Framework de testing |
| `pe.indigital.toh.spring.utils` | `foundation-toh-spring-boot-httpclient` | 3.18.10 | compile | Foundation lib: SipCardExecutor, auth, Redis, HTTP client |
| `pe.indigital.toh.spring.utils` | `exception-handler` | 3.18.10 | compile | Manejo centralizado de excepciones (modo UX) |
| `pe.indigital.tunki.common` | `tunki-common` | 1.5.0 | compile | Utilidades comunes del ecosistema Tunki |
| `org.projectlombok` | `lombok` | (parent managed) | compile (optional) | Generacion de codigo (getters, constructors, builders) |
| `org.jetbrains` | `annotations` | 24.1.0 | compile | Anotaciones de nulabilidad (`@NotNull`) |

### Repositorios Maven

| ID | URL |
|----|-----|
| `BackendArtifactsInDigitalpePro` | `https://pkgs.dev.azure.com/InDigitalpe/_packaging/BackendArtifactsInDigitalpePro@Local/maven/v1` |

### Build Plugins

| Plugin | Proposito |
|--------|-----------|
| `maven-compiler-plugin` | Compilacion con Lombok annotation processor |
| `spring-boot-maven-plugin` | Empaquetado fat JAR (excluye Lombok) |
| `jacoco-maven-plugin` (0.8.11) | Cobertura de codigo. Excluye: `MainApplication`, `*Test.java`, `config/**`, `*Constants.java` |

---

## 7. Integraciones

### Diagrama de Integraciones

```
                    +-------------------+
                    |      Apigee       |
                    +--------+----------+
                             |
                             v
                +---------------------------+
                |   us-ux-details-toh       |
                |   (este servicio)         |
                +--+--------+--------+-----+
                   |        |        |
     +-------------+   +----+----+  +----+
     |                 |         |       |
     v                 v         v       v
+-----------+  +--------+  +----------+  +------------+
| us-comp-  |  | us-gw- |  | us-core- |  | us-domain- |
| cmd-otp   |  | auth-  |  | customer |  | details-   |
| :8080     |  | foh    |  | :8080    |  | toh :8080  |
|           |  | :8080  |  |          |  |            |
| OTP       |  | OAuth2 |  | Customer |  | Card data  |
| validate  |  | tokens |  | resolver |  | encrypt    |
+-----------+  +--------+  +----------+  +------------+
```

### Detalle de Integraciones

| Servicio Destino | URL Base | Protocolo | Endpoint | Metodo | Proposito |
|------------------|----------|-----------|----------|--------|-----------|
| `us-domain-details-toh` | `http://us-domain-details-toh-service:8080` | HTTP/REST | `/domain/detail/toh/v1/card/data` | POST | Obtener datos encriptados de tarjeta |
| `us-component-cmd-otp` | `http://us-component-cmd-otp-service:8080` | HTTP/REST | `/otp/validate` | PUT | Validar codigo OTP |
| `us-core-customer` | `http://us-core-customer-service:8080` | HTTP/REST | (via Foundation) | GET | Resolucion de customer ID |
| `us-gateway-auth-foh` | `http://us-gateway-auth-foh-service:8080` | HTTP/REST | `/gateway/auth-foh` | POST | Obtener token OAuth2 de FOH |
| Redis | `localhost:6379` | Redis (Jedis) | N/A | GET/SET | Cache de tokens FOH (TTL: 250s) |

### Cadena de Invocacion Completa

```
App -> Apigee -> us-ux-details-toh -> us-component-cmd-otp (OTP)
                                   -> us-domain-details-toh -> FOH API (datos tarjeta)
                                   -> (Foundation) -> us-gateway-auth-foh -> FOH (OAuth2)
                                   -> (Foundation) -> us-core-customer (customer resolution)
                                   -> (Foundation) -> Redis (cache token)
```

### Upstream (quien llama a este servicio)

| Origen | Protocolo | Contexto |
|--------|-----------|----------|
| Apigee (API Gateway externo) | HTTPS | Redirige requests de la app movil |

---

## 8. Configuracion

### application.yml - Analisis Completo

#### Configuracion de Aplicacion

| Propiedad | Valor | Variable de Entorno | Descripcion |
|-----------|-------|---------------------|-------------|
| `spring.application.name` | `us-ux-details` | - | Nombre de la aplicacion |
| `spring.profiles.active` | dinamico | `APP_ENVIRONMENT` | Perfil activo (dev, qa, prod) |
| `spring.threads.virtual.enabled` | `true` | - | Virtual Threads de Java 21 habilitados |
| `server.port` | `8080` | `APP_PORT` | Puerto del servidor |
| `environment` | dinamico | `APP_ENVIRONMENT` | Ambiente de deployment |
| `version` | `release-{APP_RELEASE}` | `APP_RELEASE` | Version del release |
| `image.tag` | dinamico | `AZURE_DEVOPS_BUILD_VERSION` | Tag de imagen Docker |

#### Logging y Management

| Propiedad | Valor | Descripcion |
|-----------|-------|-------------|
| `logging.level.ROOT` | `INFO` | Nivel de log raiz |
| `management.endpoints.web.exposure.include` | `health, info, metrics` | Endpoints Actuator expuestos |

#### Foundation Library

| Propiedad | Valor | Variable de Entorno | Descripcion |
|-----------|-------|---------------------|-------------|
| `foundation.httpclient.ttl` | `5` segundos | `HTTP_CLIENT_TTL` | TTL del HTTP client |
| `foundation.services-api.core-customer` | `http://us-core-customer-service:8080` | `CORE_CUSTOMER` | URL del servicio de customer |
| `foundation.services-api.gateway-auth` | `http://us-gateway-auth-foh-service:8080` | `GATEWAY_AUTH` | URL del gateway de autenticacion |
| `foundation.redis.host` | `localhost` | `REDIS_HOST` | Host de Redis |
| `foundation.redis.port` | `6379` | `REDIS_PORT` | Puerto de Redis |
| `foundation.redis.ttl` | `250` segundos | `TTL_TOKEN_FOH` | TTL del token FOH en Redis |

#### Servicios Externos

| Propiedad | Valor | Variable de Entorno | Descripcion |
|-----------|-------|---------------------|-------------|
| `services-api.us-domain-details.base-url` | `http://us-domain-details-toh-service:8080` | `DOMAIN_DETAILS` | URL del domain details |
| `services-api.us-component-cmd-otp.base-url` | `http://us-component-cmd-otp-service:8080` | `OTP_COMPONENT` | URL del componente OTP |

#### Exception Handler

| Propiedad | Valor | Descripcion |
|-----------|-------|-------------|
| `toh.exception-handler.enabled` | `true` | Exception handler activo |
| `toh.exception-handler.response-type` | `UX` | Formato de respuesta para frontend |
| `toh.exception-handler.message-sanitization.enabled` | `true` | Sanitizacion de mensajes habilitada |
| `toh.exception-handler.message-sanitization.default-message` | `"Algo inesperado ocurrio. Estamos trabajando para solucionarlo."` | Mensaje generico para errores |

#### Postman Mock Server

| Propiedad | Valor | Descripcion |
|-----------|-------|-------------|
| `toh-foundation.httpclient.postman.enabled` | `false` | Mock server deshabilitado por defecto |
| `toh-foundation.httpclient.postman.whitelist-environments` | `development, dev, qa, local` | Ambientes permitidos para mock |
| `toh-foundation.httpclient.postman.chain-mock-apps.us-domain-details-toh` | Configurable | Mock de domain-details para testing |

---

## 9. Patrones y Librerias

### 9.1 Foundation Lib: `foundation-toh-spring-boot-httpclient` (v3.18.10)

La libreria Foundation es el componente central que provee:

- **SipCardExecutor:** Patron de ejecucion HTTP que encapsula la autenticacion FOH, resolucion de customer, y ejecucion del request. Todas las llamadas downstream pasan por `SipCardExecutor.execute()`.
- **SessionService:** Maneja la sesion FOH con auto-renovacion de token OAuth2. Usa `AuthRepository` (contra `us-gateway-auth-foh`) y `CustomerRepository` (contra `us-core-customer`).
- **RedisClient:** Cliente Jedis para cache de tokens FOH (TTL: 250s, max 8 conexiones).
- **HttpExecutor:** HTTP client con TTL configurable (5s en este servicio) y soporte para interceptores Postman.
- **PostmanSipCardHttpClientInterceptor:** Interceptor que redirige llamadas a mock servers de Postman en ambientes no-productivos.

### 9.2 Patron SipCardExecutor

El flujo interno de `SipCardExecutor.execute()` para cada llamada es:

1. Verifica si hay token FOH en Redis.
2. Si no hay token o expiro, obtiene uno nuevo via `us-gateway-auth-foh` y lo cachea (TTL: 250s).
3. Resuelve el customer ID via `us-core-customer`.
4. Ejecuta el request HTTP con los headers de autenticacion y customer.
5. Deserializa la respuesta al tipo esperado.

### 9.3 Patron BuildRequest

`BuildRequest` es un `@Service` que encapsula la construccion de `SipCardHttpRequest`:

- Extrae `userId` del header `X-User-Id` del request original.
- Propaga headers adicionales: `X-Transactional-Id` y `X-App-Config`.
- Siempre agrega `Content-Type: application/json`.

### 9.4 Exception Handler (modo UX)

Configurado con `response-type: UX`, formatea excepciones para consumo del frontend:

- **Sanitizacion activa:** los mensajes de error internos se reemplazan por un mensaje generico.
- **BusinessException:** se usa para errores de negocio controlados (ej: "Lo sentimos, el OTP es invalido.").
- **Mensaje por defecto:** "Algo inesperado ocurrio. Estamos trabajando para solucionarlo."

### 9.5 Custom JSON Deserialization

`CustomJsonSerializable` implementa deserializadores estrictos:

- **StringDeserializer:** rechaza integers y booleans donde se esperan strings.
- **IntegerDeserializer:** rechaza cualquier token que no sea `VALUE_NUMBER_INT`.

Esto previene ataques de type coercion y asegura que los DTOs reciban datos del tipo correcto.

### 9.6 MDC Interceptor para Trazabilidad

`RequestHeaderInterceptor` extrae 12 headers del request HTTP entrante y los inyecta en el MDC de SLF4J:

| Header | MDC Key |
|--------|---------|
| `X-Transactional-Id` | `transactionId` |
| `access_token` | `accessToken` |
| `X-Auth-FOH` | `authFoh` |
| `X-User-Id` | `userId` |
| `X-Role-Code` | `roleCode` |
| `X-Application` | `application` |
| `X-Platform` | `platform` |
| `X-Device-Id` | `deviceId` |
| `X-Device-UUID` | `deviceUuid` |
| `X-Device-Ip` | `deviceIp` |
| `X-App-Version` | `appVersion` |
| `X-Model` | `model` |

El MDC se limpia en `afterCompletion` para evitar contaminacion entre requests.

---

## 10. Mapeo a Migracion v3

### Servicio Destino: `bs-sip-toh-card-cvv-data`

| Aspecto | AS-IS (este servicio) | TO-BE (v3: ux-card-data) |
|---------|----------------------|--------------------------|
| **Nombre** | `us-ux-details-toh` | `bs-sip-toh-card-cvv-data` |
| **Capa** | UX BFF (capa 1 de 4) | Producto (flat, 1 capa) |
| **Endpoints** | 1 | 4 |
| **OTP** | Via `us-component-cmd-otp` | Via `us-core-user` (directo) |
| **Domain** | Servicio separado (`us-domain-details-toh`) | Absorbido dentro del MS |
| **Encriptacion** | Delegada a domain | `sip-encrypt-util` embebido |
| **Base de datos** | Ninguna | MongoDB (audit trail en `sip_card_data`) |
| **Circuit Breaker** | NO | Resilience4j (obligatorio) |
| **Cache** | NO (nunca para PCI-DSS) | NO (mantiene restriccion PCI-DSS) |
| **Timeouts** | 5s (Foundation HTTP TTL) | Per-endpoint: Tier 2 (5s) y Tier 3 (10s) |

### Endpoints v3 de `bs-sip-toh-card-cvv-data`

```yaml
POST /bs-sip-toh-card-cvv-data/v1/cards/data           # Datos sensibles (OTP + encrypt)
GET  /bs-sip-toh-card-cvv-data/v1/cards/{id}/details    # Detalle no-sensible de tarjeta
GET  /bs-sip-toh-card-cvv-data/v1/customers             # Datos del cliente
GET  /bs-sip-toh-card-cvv-data/v1/customers/validation  # Validar elegibilidad
```

### Servicios Core consumidos en v3

| Core Service | Proposito |
|-------------|-----------|
| `us-core-customer` | Validar elegibilidad del cliente |
| `us-core-account` | Obtener datos de tarjeta (encriptados del core) |
| `us-core-user` | Generar y validar OTP (directo, sin componente intermedio) |

### Que se elimina en v3

- **`us-domain-details-toh`:** absorbido completamente dentro de `bs-sip-toh-card-cvv-data`.
- **`us-component-cmd-otp`** como intermediario: OTP pasa a ser directo contra `us-core-user`.
- **`us-gateway-auth-foh`** como servicio dedicado: autenticacion embebida en Foundation lib de cada MS.
- **Capa Gateway completa:** eliminada.

---

## 11. Deuda Tecnica

### Resumen de Complejidad

| Metrica | Valor | Clasificacion |
|---------|-------|---------------|
| Controllers | 1 | **Baja** |
| Clases `@Service` | 4 | **Baja** |
| Endpoints | 1 | **Baja** |
| Archivos Java | 22 | **Baja** |
| Integraciones downstream | 4 (OTP, domain, auth, customer) | **Media** |
| Complejidad general | **Baja** | Servicio simple y bien enfocado |

### Hallazgos de Deuda Tecnica

| # | Hallazgo | Severidad | Detalle |
|---|----------|-----------|---------|
| 1 | **No tiene Circuit Breaker** | Alta | Para un servicio que maneja datos PCI-DSS, la falta de circuit breaker es riesgosa. Si `us-domain-details-toh` o `us-component-cmd-otp` se degradan, los threads se bloquean hasta el timeout (5s Foundation). |
| 2 | **Timeout unico via Foundation (5s)** | Media | Todas las llamadas downstream comparten el mismo TTL de 5s. No hay diferenciacion entre la validacion OTP (que deberia ser rapida, ~1-2s) y la obtencion de datos encriptados de FOH (que podria tardar mas). |
| 3 | **Catch generico en `otpValidate()`** | Media | `CardServiceImpl.otpValidate()` captura `Exception` generica y lanza siempre el mismo `BusinessException`. Esto oculta errores de red, timeouts, y otros fallos no relacionados al OTP, dificultando el diagnostico. |
| 4 | **Sin retry automatico** | Baja | No hay mecanismo de retry para fallos transitorios en las llamadas a OTP o domain. Un error de red momentaneo resulta directamente en un error para el usuario. |
| 5 | **@CrossOrigin(origins = "*")** | Media | El controller permite CORS desde cualquier origen. En produccion, esto deberia estar restringido a los dominios permitidos o gestionado por Apigee. |
| 6 | **Sin validacion de request** | Media | `CardDataRequest` no tiene anotaciones `@Valid`, `@NotBlank`, o `@NotNull`. Un request con campos vacios pasaria al servicio OTP y fallaria alli en lugar de fallar rapido. |
| 7 | **Redis sin alta disponibilidad** | Baja | `FoundationConfig` configura un solo host Redis (`localhost:6379`) sin sentinel ni cluster. En produccion depende de variables de entorno pero no hay configuracion de failover. |
| 8 | **Sin metricas custom** | Baja | No hay metricas personalizadas para monitorear: tasa de exito/fallo de OTP, latencia de domain, o intentos de acceso a datos PCI. Solo expone Actuator basico (`health`, `info`, `metrics`). |

---

## 12. Referencias

### Documentos Relacionados

| Documento | Ruta | Seccion Relevante |
|-----------|------|-------------------|
| Guia Tecnica AS-IS | `docs/architecture/technical-guide-as-is.md` | Seccion 5.1.7 (lineas 805-841) |
| Propuesta Migracion v3 | `docs/architecture/migration-proposal-v3.md` | Seccion 4.4 (`bs-sip-toh-card-cvv-data`) |
| Tabla de Complejidad | `docs/architecture/technical-guide-as-is.md` | Seccion 8.2 (linea 1685) |
| Foundation Libraries | `docs/architecture/technical-guide-as-is.md` | Seccion 7.1 y 8.4 |
| Hallazgos Criticos | `docs/architecture/technical-guide-as-is.md` | Seccion 8.1 (deuda tecnica global) |

### Repositorios Relacionados

| Repositorio | Relacion | Proposito |
|-------------|----------|-----------|
| `us-domain-details-toh` | Downstream directo | Domain layer para datos PCI-DSS. Maneja encriptacion RSA+AES y firma JWT. |
| `us-component-cmd-otp` | Downstream directo | Componente de validacion OTP Agora. |
| `us-core-customer` | Via Foundation | Resolucion de customer ID. |
| `us-gateway-auth-foh` | Via Foundation | Autenticacion OAuth2 contra FOH. |
| `foundation-toh-spring-boot-httpclient` | Dependencia (v3.18.10) | Libreria Foundation compartida. |
| `exception-handler` | Dependencia (v3.18.10) | Manejo de excepciones (modo UX). |
| `tunki-common` | Dependencia (v1.5.0) | Utilidades comunes Tunki. |

### Ruta del Codigo Fuente

```
D:\works\novacomp\somosoh\code-Tunki\us-ux-details-toh\
|-- pom.xml
|-- src\main\java\pe\indigital\tunki\us_ux_details_toh\
|-- src\main\resources\application.yml
```
