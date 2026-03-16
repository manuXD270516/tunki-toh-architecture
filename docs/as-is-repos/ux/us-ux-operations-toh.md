# us-ux-operations-toh — Documento Tecnico

> **Ultima actualizacion:** 2026-03-09
> **Fuente:** Analisis de codigo fuente + `technical-guide-as-is.md` + `migration-proposal-v3.md`

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-operations-toh` |
| **groupId** | `pe.indigital.tunki.ux` |
| **version** | `1.0.0` |
| **Spring Boot** | 3.5.6 |
| **Spring Cloud** | 2025.0.0 |
| **Java** | 21 |
| **Puerto** | 8080 (`${APP_PORT:8080}`) |
| **Base Path** | `/operations-toh/v1/pin` |
| **Virtual Threads** | No habilitado |
| **Circuit Breaker** | Si — Resilience4j (UNICO servicio con CB en el ecosistema AS-IS) |
| **Spring Security** | No presente |
| **Foundation Lib** | `foundation-toh-spring-boot-httpclient` 3.18.5 + `encryption` 3.4.1 |
| **Exception Handler** | Modo `UX` |

---

## 2. Proposito y Contexto de Negocio

### Feature SIP #04: Cambio de PIN

Este microservicio gestiona el **cambio de PIN de la tarjeta de credito OH** — una operacion de alta seguridad que requiere validacion OTP, encriptacion RSA/AES y control de intentos contra fuerza bruta (max 3 cambios cada 24 horas).

### Posicion en el Ecosistema

- **Capa:** UX (BFF) — primer punto de contacto despues de Apigee
- **Feature SIP:** #04 — Cambio de PIN
- **Complejidad:** Baja (1 controller, 6 `@Service`, 1 endpoint)
- **Diferenciador critico:** Es el **UNICO servicio de los 18 que implementa circuit breaker** (Resilience4j), convirtiendolo en el ejemplo de referencia para resiliencia en el ecosistema

### Flujo de Negocio del Usuario

1. El usuario accede desde la configuracion de su tarjeta en la app
2. La app valida elegibilidad y solicita OTP
3. El usuario ingresa el OTP recibido
4. El usuario ingresa el nuevo PIN (encriptado en cliente con RSA+AES)
5. El servicio valida OTP, desencripta PIN, valida reglas de negocio, y envia al core
6. Maximo 3 intentos exitosos de cambio de PIN en 24 horas

### Destino en Migracion v3

Migra directamente a **`bs-sip-toh-card-change-pin`** (Capa Negocio). El circuit breaker se universaliza a todos los MS v3.

---

## 3. Arquitectura Interna

### Estructura de Paquetes

```
pe.indigital.tunki.ux.us_ux_operations_toh/
|-- UsUxOperationsTohApplication.java          # Main class
|-- config/
|   |-- RequestHeaderInterceptor.java          # MDC logging interceptor
|   |-- foundation/
|   |   |-- EncryptProperties.java             # @ConfigurationProperties AES/RSA
|   |   |-- EncryptUtilConfig.java             # Beans de encriptacion (RSA+AES)
|   |   |-- FoundationConfig.java              # SipCardExecutor, Redis, Session, Decrypter
|   |-- web/
|       |-- ApplicationConfig.java             # PropertySources placeholder
|       |-- CustomJsonSerializable.java        # Deserializers estrictos (String, Integer)
|       |-- WebConfig.java                     # Registra RequestHeaderInterceptor
|-- controller/
|   |-- PinController.java                     # UNICO controller — POST /change
|-- domain/
|   |-- customer/
|   |   |-- Customer.java                      # DTO con 14 campos (datos del cliente)
|   |-- pin/
|       |-- AttemptCounter.java                # Contador serializable para Redis
|       |-- PinChangeRequest.java              # Request DTO (implements CouldDecrypt)
|       |-- PinChangeResponse.java             # Response DTO (code + message)
|-- repositories/
|   |-- CustomerRepository.java                # Interface: getCustomer()
|   |-- OtpRepository.java                     # Interface: validateOtp()
|   |-- PinRepository.java                     # Interface: pinChange()
|   |-- domian/otp/                            # NOTA: typo "domian" en package name
|   |   |-- OTPAgoraValidateResponse.java      # Response: result (String)
|   |   |-- OTPValidateRequest.java            # Request: otpId, userInfo, operationInfo, code
|   |   |-- OperationInfoValidation.java       # DTO: operationType
|   |   |-- UserInfoValidation.java            # DTO: identifier (userId)
|   |-- impl/
|       |-- CustomerRepositoryImpl.java        # GET /gateway/q-toh/v1/customer via SipCardExecutor
|       |-- OtpRepositoryImpl.java             # PUT /otp/validate via SipCardExecutor
|       |-- PinRepositoryImpl.java             # POST /domain/operation/toh/v1/pin/change via SipCardExecutor
|-- services/
|   |-- PinService.java                        # Interface: pinChange()
|   |-- impl/
|       |-- PinServiceImpl.java                # Logica principal: OTP -> Decrypt -> Validate -> Change
|       |-- pin_validations/
|           |-- DailyAttemptService.java        # Control de intentos (Redis, max 3/dia)
|           |-- PinValidator.java              # Validaciones: formato, digitos iguales, consecutivos, fecha nacimiento
|-- utils/
    |-- BuildRequest.java                      # Factory de SipCardHttpRequest
    |-- Constants.java                         # VALIDATED, OTP_INVALID_MESSAGE, headers
    |-- RequestContextUtil.java                # Extrae HttpServletRequest del contexto
    |-- RequestHeadersEnum.java                # 12 headers estandar (X-User-Id, X-Transactional-Id, etc.)
```

### Diagrama de Capas

```
                    +-------------------+
                    |   PinController   |   @RestController
                    +--------+----------+
                             |
                    +--------v----------+
                    |   PinServiceImpl   |   @Service (logica principal)
                    +--------+----------+
                             |
              +--------------+---------------+
              |              |               |
     +--------v-----+ +-----v------+ +------v---------+
     | OtpRepository | | PinValidator| | PinRepository  |   Interfaces
     +--------+------+ +-----+------+ +------+---------+
              |              |               |
     +--------v------+ +----v---------+ +---v-----------+
     | OtpRepoImpl   | | DailyAttempt | | PinRepoImpl   |   @Service (impl)
     | (SipExecutor) | | Service      | | (SipExecutor) |
     +---------------+ | (RedisClient)| +---------------+
                        +--------------+
                             |
                    +--------v----------+
                    | CustomerRepoImpl  |   @Service (SipExecutor)
                    +-------------------+
```

### Clases Clave y Responsabilidades

| Clase | Tipo | Responsabilidad |
|-------|------|-----------------|
| `PinController` | Controller | Unico punto de entrada REST. Delega a `PinService` |
| `PinServiceImpl` | Service | Orquesta: sanitizar input, validar OTP, desencriptar PIN, validar reglas, ejecutar cambio, registrar intento |
| `PinValidator` | Service | 4 validaciones de PIN: formato (4 digitos), digitos iguales, consecutivos, fecha de nacimiento |
| `DailyAttemptService` | Service | Control de intentos diarios via Redis. Max 3 por usuario. TTL hasta medianoche (zona America/Lima) |
| `CustomerRepositoryImpl` | Repository | Obtiene datos del cliente via gateway para validar fecha de nacimiento |
| `OtpRepositoryImpl` | Repository | Valida OTP via us-component-cmd-otp con feature code `TOH_PIN_CHANGE_FLOW` |
| `PinRepositoryImpl` | Repository | Envia cambio de PIN al domain-operations-toh |
| `BuildRequest` | Utility | Construye `SipCardHttpRequest` con headers propagados (X-Transactional-Id, X-App-Config) |
| `RequestHeaderInterceptor` | Interceptor | Propaga 12 headers HTTP al MDC de SLF4J para trazabilidad |
| `FoundationConfig` | Config | Configura SipCardExecutor, RedisClient, SessionService, Decrypter, Encrypter |
| `EncryptUtilConfig` | Config | Configura RSA (PKCS1) + AES (CBC/PKCS5) para desencriptacion del PIN |

---

## 4. Diagrama de Flujo en el Ecosistema

```mermaid
sequenceDiagram
    autonumber
    participant App as App Movil
    participant Apigee as Apigee Gateway
    participant UxOps as us-ux-operations-toh
    participant OTP as us-component-cmd-otp
    participant GwQry as us-gateway-qry-toh-apigee-private
    participant Domain as us-domain-operations-toh
    participant Redis as Redis (Foundation + Attempts)
    participant AuthFOH as us-gateway-auth-foh
    participant CoreCust as us-core-customer

    Note over App: Usuario tap "Cambiar PIN"

    App->>Apigee: POST /operations-toh/v1/pin/change
    Apigee->>UxOps: Forward (headers: X-User-Id, X-Transactional-Id, etc.)

    Note over UxOps: 1. Sanitizar token y PIN (whitespace)

    UxOps->>OTP: PUT /otp/validate (otpId, code, TOH_PIN_CHANGE_FLOW)
    Note over UxOps,OTP: SipCardExecutor: auth FOH automatica

    alt Primera llamada del SipCardExecutor
        UxOps->>AuthFOH: POST /auth (obtener token FOH)
        AuthFOH-->>UxOps: Token FOH
        UxOps->>Redis: Cache token (TTL 250s)
    end

    OTP-->>UxOps: result: "VALIDATED"

    Note over UxOps: 2. Desencriptar PIN (RSA+AES via Decrypter)

    UxOps->>Redis: GET pin_toh_change_attempts_{userId}
    Redis-->>UxOps: AttemptCounter (count < 3?)

    Note over UxOps: 3. Validar PIN (formato, iguales, consecutivos)

    UxOps->>GwQry: GET /gateway/q-toh/v1/customer
    Note over UxOps,GwQry: Obtener datos cliente para validar fecha nacimiento

    alt Primera llamada del SipCardExecutor
        GwQry->>CoreCust: Resolver customer
    end

    GwQry-->>UxOps: Customer (birthDate)

    Note over UxOps: 4. Validar PIN != anio de nacimiento

    UxOps->>Domain: POST /domain/operation/toh/v1/pin/change
    Domain-->>UxOps: PinChangeResponse (code, message)

    Note over UxOps: 5. Registrar intento exitoso

    UxOps->>Redis: SAVE pin_toh_change_attempts_{userId} (TTL hasta medianoche)

    UxOps-->>Apigee: PinChangeResponse
    Apigee-->>App: Resultado final
```

---

## 5. Endpoints REST

### Endpoint Unico

| Metodo | Path | Descripcion |
|--------|------|-------------|
| POST | `/operations-toh/v1/pin/change` | Cambiar PIN de tarjeta de credito |

**CORS:** Habilitado para todos los origenes (`*`), solo metodo POST.

### Request DTO: `PinChangeRequest`

```json
{
  "otpCode": "123456",
  "otpId": "uuid-del-otp",
  "pin": "base64-rsa-aes-encrypted-pin",
  "token": "base64-rsa-token"
}
```

| Campo | Tipo | Descripcion |
|-------|------|-------------|
| `otpCode` | String | Codigo OTP ingresado por el usuario |
| `otpId` | String | Identificador del OTP generado previamente |
| `pin` | String | PIN nuevo encriptado con RSA+AES (4 digitos, campo marcado como `CouldDecrypt`) |
| `token` | String | Token de encriptacion RSA (clave simetrica AES envuelta) |

### Response DTO: `PinChangeResponse`

```json
{
  "code": 0,
  "message": "PIN actualizado exitosamente"
}
```

| Campo | Tipo | Descripcion |
|-------|------|-------------|
| `code` | int | Codigo de resultado de la operacion |
| `message` | String | Mensaje descriptivo del resultado |

### Headers Requeridos

| Header | Proposito |
|--------|-----------|
| `X-User-Id` | Identificador del usuario (obligatorio para intentos y OTP) |
| `X-Transactional-Id` | ID de traza (propagado a downstream) |
| `X-App-Config` | Configuracion de la app (propagado a downstream) |

### Mensajes de Error

| Situacion | HTTP Status | Mensaje |
|-----------|-------------|---------|
| OTP invalido o expirado | 422 | "Lo sentimos, el OTP es invalido." |
| Limite de intentos superado | 422 | "Has superado el limite de intentos para cambio de PIN." |
| PIN no tiene 4 digitos | 422 | "PIN incompleto." |
| PIN con digitos iguales (ej: 1111) | 422 | "Clave no debe tener numeros iguales." |
| PIN con digitos consecutivos (ej: 1234) | 422 | "Clave no debe tener numeros consecutivos." |
| PIN = anio de nacimiento | 422 | "No fue posible cambiar la clave PIN. Intenta nuevamente con otro." |
| Error HTTP al cambiar PIN | 422 | "No fue posible cambiar la clave PIN. Intenta nuevamente con otro." |

---

## 6. Dependencias Maven

### Dependencias de Aplicacion

| GroupId | ArtifactId | Version | Proposito |
|---------|-----------|---------|-----------|
| `org.springframework.boot` | `spring-boot-starter-actuator` | (BOM 3.5.6) | Health, info, metrics endpoints |
| `org.springframework.boot` | `spring-boot-starter-data-rest` | (BOM 3.5.6) | REST data support |
| `org.springframework.boot` | `spring-boot-starter-web` | (BOM 3.5.6) | Servidor web embebido (Tomcat) |
| `org.springframework.cloud` | `spring-cloud-starter-circuitbreaker-resilience4j` | (BOM 2025.0.0) | Circuit breaker, bulkhead, retry |
| `pe.indigital.tunki.common` | `tunki-common` | 1.5.0 | Utilidades comunes Tunki |
| `pe.indigital.toh.foundation` | `encryption` | 3.4.1 | Encriptacion RSA+AES (modulo SIP) |
| `pe.indigital.toh.spring.utils` | `foundation-toh-spring-boot-httpclient` | 3.18.5 | SipCardExecutor, HttpClient, session FOH |
| `pe.indigital.toh.spring.utils` | `exception-handler` | 3.18.5 | Manejo de excepciones modo UX |
| `pe.indigital.toh.spring.utils` | `swagger-openapi` | 3.18.5 | Documentacion OpenAPI/Swagger |
| `net.logstash.logback` | `logstash-logback-encoder` | 7.4 | Logs en formato JSON (Logstash) |
| `org.projectlombok` | `lombok` | (BOM) | Reduccion de boilerplate (optional) |

### Dependencias de Test

| GroupId | ArtifactId | Scope |
|---------|-----------|-------|
| `org.springframework.boot` | `spring-boot-starter-test` | test |

### Plugins de Build

| Plugin | Version | Proposito |
|--------|---------|-----------|
| `maven-compiler-plugin` | (default) | Compilacion con Lombok annotation processor |
| `maven-surefire-plugin` | (default) | Ejecucion de tests con Mockito agent |
| `spring-boot-maven-plugin` | (BOM) | Empaquetado de JAR ejecutable (excluye Lombok) |
| `jacoco-maven-plugin` | 0.8.11 | Cobertura de codigo (excluye: MainApplication, utils, config, domain, tests) |

### Repositorios Maven

- **Azure DevOps:** `BackendArtifactsInDigitalpePro` (releases + snapshots)

---

## 7. Integraciones

### Servicios Downstream

| Servicio | URL Base | Path | Metodo | Proposito | Mecanismo |
|----------|----------|------|--------|-----------|-----------|
| `us-domain-operations-toh` | `http://us-domain-operations-toh-service:8080` | `/domain/operation/toh/v1/pin/change` | POST | Ejecutar cambio de PIN en core | SipCardExecutor |
| `us-component-cmd-otp` | `http://us-component-cmd-otp-service:8080` | `/otp/validate` | PUT | Validar codigo OTP | SipCardExecutor |
| `us-gateway-qry-toh-apigee-private` | `http://us-gateway-qry-toh-apigee-private-service:8080` | `/gateway/q-toh/v1/customer` | GET | Obtener datos del cliente (fecha nacimiento) | SipCardExecutor |
| `us-gateway-auth-foh` | `http://us-gateway-auth-foh-service:8080` | (auth endpoint) | POST | Obtener token OAuth2 FOH (automatico via Foundation) | Foundation lib |
| `us-core-customer` | `http://us-core-customer-service:8080` | (customer endpoint) | GET | Resolver customer ID (automatico via Foundation) | Foundation lib |

### Servicios Upstream (Callers)

| Caller | Descripcion |
|--------|-------------|
| **Apigee** | API Gateway externo. Enruta trafico desde la app movil |

### Timeout por Integracion

| Integracion | Timeout Actual | Timeout Recomendado (v3) |
|-------------|---------------|--------------------------|
| Foundation HTTP Client | 5s (`foundation.httpclient.ttl`) | 5s (mantener) |
| Redis auth cache | TTL 250s (`foundation.redis.ttl`) | 250s (mantener) |

> **Nota:** A diferencia de otros servicios que usan 100s de timeout, este servicio usa el Foundation lib con TTL de 5s, lo cual es adecuado.

---

## 8. Configuracion

### application.yml — Analisis Completo

#### Identidad y Despliegue

| Propiedad | Valor | Variable de Entorno |
|-----------|-------|---------------------|
| `spring.application.name` | `us-ux-operations-toh` | — |
| `spring.profiles.active` | (runtime) | `APP_ENVIRONMENT` |
| `server.port` | 8080 | `APP_PORT` |
| `version` | release-{build} | `APP_RELEASE` |
| `image.tag` | (build version) | `AZURE_DEVOPS_BUILD_VERSION` |

#### Foundation Library

| Propiedad | Default | Variable de Entorno | Descripcion |
|-----------|---------|---------------------|-------------|
| `foundation.services-api.core-customer` | `http://us-core-customer-service:8080` | `CORE_CUSTOMER` | URL del servicio core customer |
| `foundation.services-api.gateway-auth` | `http://us-gateway-auth-foh-service:8080` | `GATEWAY_AUTH` | URL del servicio auth FOH |
| `foundation.redis.host` | `localhost` | `REDIS_HOST` | Host de Redis |
| `foundation.redis.port` | `6379` | `REDIS_PORT` | Puerto de Redis |
| `foundation.redis.ttl` | `250` (segundos) | `TTL_TOKEN_FOH` | TTL del cache de token FOH |
| `foundation.httpclient.ttl` | `5` (segundos) | `HTTP_CLIENT_TTL` | Timeout del HTTP client |

#### Encriptacion (SENSIBLE)

| Propiedad | Variable de Entorno | Descripcion |
|-----------|---------------------|-------------|
| `app.encrypt.aes-password` | `ENCRYPT_AES_PASSWORD` | Password para encriptacion AES-CBC-PKCS5 |
| `app.encrypt.rsa-public-key` | `ENCRYPT_RSA_PUBLIC_KEY` | Certificado X.509 (Base64) para RSA-PKCS1 |
| `app.encrypt.rsa-private-key` | `ENCRYPT_RSA_PRIVATE_KEY` | Clave privada RSA (Base64, PEM encrypted DES-EDE3-CBC) |
| `app.encrypt.rsa-private-key-password` | `ENCRYPT_RSA_PRIVATE_KEY_PASSWORD` | Password de la clave privada RSA |

> **ALERTA DE SEGURIDAD:** Los valores default en el YML contienen credenciales reales de entorno de desarrollo/QA. En produccion se inyectan via variables de entorno, pero los defaults representan una vulnerabilidad si el repositorio es accesible.

#### Integraciones Downstream

| Propiedad | Default | Variable de Entorno |
|-----------|---------|---------------------|
| `services-api.domain-operation-toh.base-url` | `http://us-domain-operations-toh-service:8080` | `OPERATION_DOMAIN` |
| `services-api.us-component-cmd-otp.base-url` | `http://us-component-cmd-otp-service:8080` | `OTP_COMPONENT` |
| `services-api.us-gateway-qry-toh.base-url` | `http://us-gateway-qry-toh-apigee-private-service:8080` | `GATEWAY_QRY_TOH` |

#### Exception Handler

| Propiedad | Valor |
|-----------|-------|
| `toh.exception-handler.response-type` | `UX` (formato para frontend, mensaje sanitizado) |

#### Actuator

| Propiedad | Valor |
|-----------|-------|
| `management.endpoints.web.exposure.include` | `health, info, metrics` |

#### Logging

| Propiedad | Valor |
|-----------|-------|
| `logging.level.ROOT` | `INFO` |

#### Circuit Breaker

> **Nota importante:** Aunque `spring-cloud-starter-circuitbreaker-resilience4j` esta en las dependencias Maven, **no hay configuracion explicita de Resilience4j en el `application.yml`**. Esto significa que el circuit breaker opera con los valores default de Resilience4j. No se encontraron anotaciones `@CircuitBreaker`, `@Retry` o `@Bulkhead` en el codigo fuente analizado. La dependencia existe pero su configuracion y uso activo no son evidentes en el codigo actual.

---

## 9. Patrones y Librerias

### 9.1 Foundation Library: SIP + Encryption

Este servicio usa la variante **SIP** del Foundation lib (no la variante `foundation-toh-spring-boot-httpclient` generica):

- **SipCardExecutor:** Wrapper HTTP que automaticamente obtiene sesion FOH (token OAuth2) antes de cada llamada
- **Auto-auth:** Token FOH cacheado en Redis con TTL de 250s
- **Customer resolution:** Resuelve customer ID automaticamente via `us-core-customer-service`
- **Encryption module:** `pe.indigital.toh.foundation.modules.encryption` para RSA+AES

### 9.2 Patron de Encriptacion RSA+AES

El PIN viaja encriptado desde el cliente movil hasta este servicio:

1. **Cliente:** Genera clave AES simetrica aleatoria
2. **Cliente:** Encripta PIN con AES-CBC-PKCS5
3. **Cliente:** Encripta clave AES con RSA-PKCS1 (clave publica del servidor)
4. **Servicio:** `Decrypter.decrypt(request)` desencripta el token RSA para obtener la clave AES, luego desencripta el PIN
5. **`PinChangeRequest` implementa `CouldDecrypt`:** El campo `pin` esta marcado en `decryptFields()` para desencriptacion automatica

### 9.3 Control de Intentos (Brute-Force Protection)

- **Clave Redis:** `pin_toh_change_attempts_{X-User-Id}`
- **Contador:** `AttemptCounter` (Serializable) con campo `count`
- **Limite:** 3 intentos por dia (MAX_ATTEMPTS = 3)
- **TTL:** Segundos hasta medianoche hora Lima (`America/Lima`)
- **Metodo:** `synchronized` en `recordAttempt()` para thread-safety local
- **Validacion:** `DailyAttemptService.isBlocked()` verifica `count >= 3`

### 9.4 Validaciones de PIN (`PinValidator`)

4 reglas de validacion secuenciales:

| # | Validacion | Ejemplo Rechazado | Mensaje |
|---|-----------|-------------------|---------|
| 1 | Formato: exactamente 4 digitos | `12A`, `12345` | "PIN incompleto." |
| 2 | Digitos iguales | `1111`, `0000` | "Clave no debe tener numeros iguales." |
| 3 | Digitos consecutivos (asc/desc) | `1234`, `9876` | "Clave no debe tener numeros consecutivos." |
| 4 | Anio de nacimiento del titular | `1990` (si nacio en 1990) | "No fue posible cambiar la clave PIN..." |

### 9.5 Exception Handler Modo UX

Usa la libreria `exception-handler` v3.18.5 con modo de respuesta `UX`:
- Formato de error orientado al frontend
- Mensaje sanitizado por defecto: "Algo inesperado ocurrio. Estamos trabajando para solucionarlo."
- `BusinessException` con `HttpStatus.UNPROCESSABLE_ENTITY` (422) para errores de negocio

### 9.6 Request Header Propagation

- **RequestHeaderInterceptor:** Interceptor MVC que copia 12 headers al MDC de SLF4J para trazabilidad en logs
- **BuildRequest:** Propaga `X-Transactional-Id` y `X-App-Config` a todas las llamadas downstream

### 9.7 Custom JSON Deserialization

- **StringDeserializer:** Rechaza numeros y booleanos donde se espera String (previene type coercion)
- **IntegerDeserializer:** Solo acepta `VALUE_NUMBER_INT` (previene parsing desde strings)

---

## 10. Mapeo a Migracion v3

### Origen y Destino

| AS-IS | v3 |
|-------|-----|
| `us-ux-operations-toh` (UX layer) | **`bs-sip-toh-card-change-pin`** (Capa Negocio) |
| `us-domain-operations-toh` (Domain layer) | Absorbido en `bs-sip-toh-card-change-pin` |

### Que Migra

| Componente | Accion en v3 |
|------------|-------------|
| PinController + PinServiceImpl | Se convierte en `bs-sip-toh-card-change-pin` con 2 endpoints |
| DailyAttemptService (Redis) | Migra a MongoDB TTL collection (`pin_attempts`) |
| PinValidator | Se mantiene, mismas reglas de negocio |
| OTP validation (via us-component-cmd-otp) | Migra a llamada directa a `us-core-user` |
| Customer query (via gateway-qry-toh) | Migra a llamada directa a `us-component-cache` |
| Foundation SipCardExecutor | Se elimina. Cada MS usa WebClient/RestClient directo |
| Encriptacion RSA+AES | Se mantiene via `sip-encrypt-util` |
| Circuit breaker (Resilience4j) | Se universaliza: todos los MS v3 lo implementan |

### Diagrama Antes/Despues

```
AS-IS (3 capas, 5 servicios involucrados):
===========================================

  App --> Apigee --> us-ux-operations-toh --> us-component-cmd-otp (OTP)
                           |
                           +--> us-gateway-qry-toh-apigee-private (Customer)
                           |
                           +--> us-domain-operations-toh --> (core services via ext-foh)
                           |
                           +--> Redis (auth cache + attempts)
                           |
                           +--> us-gateway-auth-foh (token FOH)
                           +--> us-core-customer (customer resolution)


v3 (1 capa, integracion directa, 2 endpoints):
===============================================

  App --> Apigee --> ux-pin --> us-core-user (OTP + PIN change)
                       |
                       +--> us-component-cache (datos tarjeta)
                       |
                       +--> MongoDB (pin_attempts, idempotency)
```

### Endpoints v3

| AS-IS | v3 |
|-------|-----|
| `POST /operations-toh/v1/pin/change` | `POST /bs-sip-toh-card-change-pin/v1/changes` |
| (no existia) | `POST /bs-sip-toh-card-change-pin/v1/validations` |

### Mejoras en v3

- **Eliminacion de capas intermedias:** No mas domain-operations-toh ni gateway-qry-toh
- **Integracion directa con core:** `us-core-user` para OTP y cambio de PIN
- **MongoDB en vez de Redis para attempts:** Change Streams, TTL nativo, auditoria
- **Circuit breaker configurado:** Per-endpoint timeout (Tier 3: 10s para PIN change)
- **Idempotency Key:** `X-Idempotency-Key` con TTL 24h en MongoDB
- **Virtual Threads o WebFlux:** Segun propuesta elegida

---

## 11. Deuda Tecnica y Observaciones

### Hallazgos del Analisis

| # | Hallazgo | Severidad | Detalle |
|---|----------|-----------|---------|
| 1 | **Circuit breaker sin configuracion** | Alta | La dependencia `resilience4j` esta presente en el POM, pero no hay configuracion en `application.yml` ni anotaciones `@CircuitBreaker` en el codigo. Opera con defaults o no se usa activamente |
| 2 | **Credenciales en defaults del YML** | Alta | AES password, RSA keys y RSA key password tienen valores default en `application.yml`. Deberian ser solo via env vars sin defaults |
| 3 | **Typo en package: `domian`** | Baja | `repositories.domian.otp` deberia ser `repositories.domain.otp`. Mismo typo existe en `us-domain-operations-toh` |
| 4 | **`synchronized` en DailyAttemptService** | Media | Thread-safety local pero no distribuida. En multi-replica, dos pods podrian registrar concurrentemente. Deberia usar Redis INCR atomico |
| 5 | **Virtual threads no habilitados** | Media | Java 21 disponible pero virtual threads no activados. El servicio bloquea threads en llamadas HTTP |
| 6 | **CORS `*` en controller** | Media | `@CrossOrigin(origins = "*")` abierto a todos los origenes. Seguridad delegada completamente a Apigee |
| 7 | **Log del request con datos sensibles** | Alta | `log.info("Starting decryption process: {}", request)` loguea el request completo antes de desencriptar. El token y PIN (aunque encriptados) se registran en logs |
| 8 | **No hay Spring Security** | Info | Seguridad completamente delegada a Apigee. Sin autenticacion/autorizacion a nivel de aplicacion |
| 9 | **`spring-boot-starter-data-rest` innecesario** | Baja | Dependencia incluida pero no se usa (no hay repositorios Spring Data expuestos como REST) |
| 10 | **Sanitizacion de PIN redundante** | Baja | `replaceAll("\\s+", "")` seguido de `.replace(" ", "+")` — el segundo replace nunca ejecuta porque el primero ya elimino todos los espacios |

### Metricas de Complejidad

| Metrica | Valor |
|---------|-------|
| Controllers | 1 |
| Clases @Service | 6 (PinServiceImpl, PinValidator, DailyAttemptService, CustomerRepoImpl, OtpRepoImpl, PinRepoImpl) |
| Endpoints | 1 |
| Interfaces | 4 (PinService, CustomerRepository, OtpRepository, PinRepository) |
| DTOs | 8 |
| Configs | 5 (FoundationConfig, EncryptUtilConfig, EncryptProperties, ApplicationConfig, WebConfig) |
| Utils | 4 (BuildRequest, Constants, RequestContextUtil, RequestHeadersEnum) |
| Total archivos Java | 31 |
| Complejidad general | **Baja** |

---

## 12. Referencias

### Documentos del Proyecto

| Documento | Seccion Relevante | Path |
|-----------|-------------------|------|
| Technical Guide AS-IS | 5.1.4 (identidad), 7 (patrones), 8 (deuda tecnica) | `docs/architecture/technical-guide-as-is.md` |
| Migration Proposal v3 | 5.4 (ux-pin), Timeline Phase 2 | `docs/architecture/migration-proposal-v3.md` |
| Migration Proposal v2 | MongoDB schemas, Outbox pattern | `docs/architecture/migration-proposal-v2.md` |

### Repositorios Relacionados

| Repositorio | Relacion |
|-------------|----------|
| `us-domain-operations-toh` | Domain layer para PIN change (absorbido en v3) |
| `us-component-cmd-otp` | Servicio de validacion OTP |
| `us-gateway-qry-toh-apigee-private` | Gateway para consultas (customer data) |
| `us-gateway-auth-foh` | Autenticacion FOH (Foundation lib) |
| `us-core-customer` | Resolucion de customer (Foundation lib) |

### Codigo Fuente

- **Repositorio:** `D:\works\novacomp\somosoh\code-Tunki\us-ux-operations-toh\`
- **Branch:** `master`
- **Main class:** `pe.indigital.tunki.ux.us_ux_operations_toh.UsUxOperationsTohApplication`
