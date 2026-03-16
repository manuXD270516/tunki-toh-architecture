# us-gateway-auth-foh - Documento Tecnico

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-auth-foh` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Version** | 1.0.0 |
| **Spring Boot** | 3.5.9 |
| **Java** | 21 |
| **Puerto** | 8080 |
| **Base Paths** | `/gateway/auth-foh`, `/gateway/public-auth-foh`, `/gateway/v0/auth-foh` |
| **Rama** | `master` |
| **Repositorio** | `us-gateway-auth-foh` |
| **Tipo** | Gateway - Autenticacion centralizada |
| **Estado v3** | **ELIMINADO** (auth embebida en Foundation lib de cada MS) |

---

## 2. Proposito y Contexto de Negocio

### Descripcion

`us-gateway-auth-foh` es el **gateway central de autenticacion OAuth2** contra la API de Financiera OH (FOH). Es el servicio **transversal mas critico** del ecosistema TOH: sin el, ningun otro microservicio puede comunicarse con FOH.

### Responsabilidades

1. **Autenticacion privada (client credentials):** Obtiene tokens OAuth2 para operaciones internas (pagos, consultas, activaciones, etc.) usando credenciales RSA+AES encriptadas.
2. **Autenticacion publica:** Genera tokens para flujos publicos (onboarding, consultas sin sesion) con credenciales separadas.
3. **Cache de tokens en Redis:** Almacena tokens con TTL dinamico (basado en `expires_in` del token o fallback de 299s) para evitar llamadas redundantes a FOH.
4. **Envio de OTP:** Proxy para enviar codigos de seguridad a traves de la API de notificaciones de FOH.

### Impacto en el Negocio

- **Punto unico de fallo:** Si este servicio cae, **todos** los flujos del ecosistema se detienen.
- **Dependencia universal:** Los 18 MS restantes dependen de este servicio via el Foundation lib (`lib-foundation-toh 3.4.4`).
- **Cache como proteccion:** Redis mitiga el impacto de latencia y rate-limiting de FOH.

---

## 3. Arquitectura Interna

### Arbol de Paquetes

```
pe.indigital.tunki.gateway
├── MainApplication.java
├── business
│   ├── domain
│   │   ├── dto
│   │   │   ├── AccessTokenFohRequest.java
│   │   │   ├── AccessTokenFohResponse.java
│   │   │   ├── AccessTokenPublicFohRequest.java
│   │   │   ├── AccessTokenPublicFohResponse.java
│   │   │   ├── AccessTokenPublicResponse.java
│   │   │   ├── AccessTokenResponse.java
│   │   │   ├── ClientInformationRequest.java
│   │   │   ├── OtpFohRequest.java
│   │   │   ├── OtpRequestRaw.java
│   │   │   └── OtpResponse.java
│   │   └── enums
│   │       └── DocumentType.java
│   ├── input
│   │   └── AuthFohService.java              (Port de entrada)
│   ├── output
│   │   └── AuthFohPort.java                 (Port de salida)
│   └── service
│       └── AuthFohServiceImpl.java          (Logica de negocio principal)
├── config
│   ├── ApplicationConfig.java
│   ├── EncryptConfig.java                   (Configuracion RSA/AES)
│   ├── RedisConfig.java                     (Jedis standalone)
│   ├── WebConfig.java
│   ├── interceptor
│   │   ├── LoggingInterceptor.java
│   │   ├── RequestHeaderInterceptor.java
│   │   └── RequestHeadersEnum.java
│   └── retrofit
│       ├── AuthFohCredentials.java          (Credenciales privadas)
│       ├── AuthFohPublicCredentials.java    (Credenciales publicas)
│       ├── HttpClientConfig.java            (OkHttp + SSL disabled)
│       ├── RetrofitRestClient.java          (Cliente generico Retrofit)
│       └── client
│           └── FohClientConfig.java         (Bean del cliente FOH)
├── controller
│   ├── AuthFohController.java               (Auth privada: 2 endpoints)
│   ├── AuthPublicFohController.java         (Auth publica: 1 endpoint)
│   ├── OtpController.java                   (OTP: 1 endpoint)
│   └── parser
│       └── AuthFohParser.java               (Mapeo DTO response)
├── service
│   ├── EncryptAuthFohService.java           (Encriptacion privada)
│   ├── EncryptAuthPublicFohService.java     (Encriptacion publica)
│   └── proxy
│       ├── AuthFohAdapter.java              (Implementacion de AuthFohPort)
│       ├── AuthFohClient.java               (Interface Retrofit - FOH API)
│       ├── RequestExecutor.java             (Ejecutor generico de requests)
│       └── RequestSupplier.java             (Supplier funcional)
└── utils
    ├── Constants.java
    ├── EncryptUtil.java                     (RSA + AES encryption)
    ├── HeaderConstants.java
    └── exception
        ├── ApiException.java
        ├── ApiExceptionHandler.java
        ├── ApiResponseError.java
        ├── ExceptionHandlerUtils.java
        └── GeneralError.java
```

### Patron Arquitectonico

Arquitectura hexagonal simplificada con **ports & adapters**:

- **Input Port:** `AuthFohService` (interface) - define las operaciones del dominio.
- **Output Port:** `AuthFohPort` (interface) - define la comunicacion con FOH.
- **Service:** `AuthFohServiceImpl` - orquesta cache Redis + encriptacion + llamada al adapter.
- **Adapter:** `AuthFohAdapter` - implementa `AuthFohPort` usando Retrofit.

---

## 4. Diagrama de Flujo en el Ecosistema

```mermaid
flowchart TB
    subgraph "Capa UX (BFF)"
        UX_OPS["ux-operations-toh"]
        UX_EECC["ux-eecc-toh"]
        UX_ACT["ux-activation-toh"]
        UX_OTHER["...otros 15 MS"]
    end

    subgraph "Foundation Lib"
        FLIB["lib-foundation-toh 3.4.4<br/>(embebido en cada MS)"]
    end

    subgraph "us-gateway-auth-foh"
        direction TB
        CTRL_PRIV["AuthFohController<br/>POST /gateway/auth-foh<br/>POST /gateway/auth-foh/user-id"]
        CTRL_PUB["AuthPublicFohController<br/>POST /gateway/public-auth-foh"]
        CTRL_OTP["OtpController<br/>POST /gateway/v0/auth-foh/otp"]
        SVC["AuthFohServiceImpl"]
        ENCRYPT["EncryptAuthFohService<br/>(RSA + AES)"]
        REDIS["RedisTemplate<br/>(Jedis Standalone)"]
        ADAPTER["AuthFohAdapter<br/>(Retrofit 3.0)"]
    end

    subgraph "Externo"
        FOH_AUTH["FOH API<br/>/agora/auth/accessToken"]
        FOH_PUB["FOH API<br/>/agorapublic/auth/accessToken"]
        FOH_OTP["FOH API<br/>/notificaciones/v1/agora/enviarCodigoSeguridad"]
        REDIS_SRV["Redis Server"]
    end

    UX_OPS & UX_EECC & UX_ACT & UX_OTHER --> FLIB
    FLIB --> CTRL_PRIV
    FLIB --> CTRL_PUB

    CTRL_PRIV --> SVC
    CTRL_PUB --> SVC
    CTRL_OTP --> SVC

    SVC --> REDIS
    SVC --> ENCRYPT
    ENCRYPT --> ADAPTER
    SVC --> ADAPTER

    ADAPTER --> FOH_AUTH
    ADAPTER --> FOH_PUB
    ADAPTER --> FOH_OTP

    REDIS --> REDIS_SRV
```

### Flujo de Autenticacion Privada (detallado)

1. MS externo (via Foundation lib) envia `POST /gateway/auth-foh` con `ClientInformationRequest` (documentType + documentNumber).
2. Si `internal=false`, se busca token en Redis con clave `{documentType}{documentNumber}`.
3. Si existe en cache, se retorna inmediatamente (cache hit).
4. Si no existe (cache miss):
   - `EncryptAuthFohService` genera un token AES aleatorio.
   - Encripta el token AES con RSA (clave publica de FOH).
   - Serializa el request a JSON y lo encripta con AES.
   - `AuthFohAdapter` envia la peticion a FOH via Retrofit.
5. Se almacena el token en Redis con TTL = `expires_in` del token (o 299s fallback).
6. Se retorna el `AccessTokenFohResponse` al MS llamante.

---

## 5. Endpoints REST

| # | Metodo | Path | Controller | Descripcion | Headers Requeridos | Request Body | Response |
|---|--------|------|-----------|-------------|-------------------|-------------|----------|
| 1 | POST | `/gateway/auth-foh` | `AuthFohController` | Auth privada (client credentials) | - | `ClientInformationRequest` (documentType, documentNumber) + query param `internal` (default: false) | `AccessTokenResponse` |
| 2 | POST | `/gateway/auth-foh/user-id` | `AuthFohController` | Auth por user ID (cache por userId) | `X-User-Id` | `ClientInformationRequest` | `AccessTokenResponse` |
| 3 | POST | `/gateway/public-auth-foh` | `AuthPublicFohController` | Auth publica (sin datos de cliente) | - | - (query param `channelCode` opcional) | `AccessTokenPublicResponse` |
| 4 | POST | `/gateway/v0/auth-foh/otp` | `OtpController` | Envio de OTP via FOH | `X-Auth-FOH` (token Bearer) | `OtpRequestRaw` | `OtpResponse` |

### Detalle de Llamadas a FOH (Retrofit)

| Endpoint Interno | Endpoint FOH | Metodo HTTP | Content-Type |
|-----------------|-------------|-------------|--------------|
| `/gateway/auth-foh` | `/agora/auth/accessToken` | POST (FormUrlEncoded) | `application/x-www-form-urlencoded` |
| `/gateway/public-auth-foh` | `/agorapublic/auth/accessToken` | POST (FormUrlEncoded) | `application/x-www-form-urlencoded` |
| `/gateway/v0/auth-foh/otp` | `/notificaciones/v1/agora/enviarCodigoSeguridad` | POST (JSON Body) | `application/json` |

---

## 6. Dependencias Maven

| Dependencia | Version | Proposito |
|------------|---------|-----------|
| `spring-boot-starter-parent` | 3.5.9 | BOM padre Spring Boot |
| `spring-boot-starter-web` | (managed) | Servidor web Tomcat embebido |
| `spring-boot-starter-validation` | (managed) | Validacion Jakarta |
| `spring-boot-starter-actuator` | (managed) | Health checks y metricas |
| `spring-data-redis` | (managed) | Abstraccion de datos Redis |
| `jedis` | (managed) | Cliente Redis (Jedis) |
| `retrofit` | 3.0.0 | Cliente HTTP para FOH API |
| `tunki-encrypt-util` | 2.1.1 | Libreria de encriptacion RSA/AES |
| `tunki-common` | 1.5.0 | Utilidades comunes (SslDisable, etc.) |
| `lib-foundation-toh (util)` | 3.4.4 | Foundation lib del ecosistema |
| `lombok` | 1.18.30 | Generacion de codigo |
| `logstash-logback-encoder` | 7.1.1 | Logs en formato JSON (ELK) |
| `mockito-inline` | 5.2.0 | (test) Mocking avanzado |
| `spring-boot-starter-test` | 3.5.9 | (test) Framework de testing |

### Plugins

| Plugin | Version | Proposito |
|--------|---------|-----------|
| `spring-boot-maven-plugin` | (managed) | Empaquetado ejecutable |
| `maven-resources-plugin` | 3.3.1 | Procesamiento de recursos |
| `jacoco-maven-plugin` | 0.8.11 | Cobertura de codigo |

---

## 7. Integraciones

### 7.1 Downstream (este servicio llama a)

| Servicio Destino | URL Base | Endpoints Consumidos | Protocolo | Timeouts |
|-----------------|----------|---------------------|-----------|----------|
| **FOH API** (Financiera OH) | `${FOH_URL}` (variable de entorno) | `/agora/auth/accessToken`, `/agorapublic/auth/accessToken`, `/notificaciones/v1/agora/enviarCodigoSeguridad` | HTTPS (Retrofit 3.0 + OkHttp) | connect=100s, read=100s, write=100s |
| **Redis** | `${REDIS_HOST}:${REDIS_PORT}` | Cache de tokens (get/set con TTL) | TCP (Jedis) | connect=5000ms, read=5000ms |

### 7.2 Upstream (servicios que llaman a este)

| Servicio Origen | Mecanismo | Descripcion |
|----------------|-----------|-------------|
| **Todos los MS del ecosistema** (18 servicios) | Via `lib-foundation-toh 3.4.4` | El Foundation lib invoca automaticamente `POST /gateway/auth-foh` cuando necesita un token FOH. Es la dependencia mas critica del ecosistema. |
| **Apigee Gateway** | HTTP directo | Para flujos publicos (`/gateway/public-auth-foh`) |

### 7.3 Headers FOH (enviados a la API de Financiera OH)

| Header | Constante | Valor |
|--------|-----------|-------|
| `codigo-canal` | `CHANNEL_CODE` | `14` (configurable) |
| `key-token` | `KEY_TOKEN` | Token AES encriptado con RSA |
| `x-api-key` | `API_KEY` | Client ID de FOH (para OTP) |
| `Authorization` | `AUTHORIZATION` | `Bearer {token}` (para OTP) |

---

## 8. Configuracion

### 8.1 application.properties (principal)

| Propiedad | Valor | Descripcion |
|-----------|-------|-------------|
| `spring.application.name` | `us-gateway-auth-foh` | Nombre del servicio |
| `server.port` | `${APP_PORT:8080}` | Puerto del servidor |
| `spring.profiles.active` | `${APP_ENVIRONMENT}` | Perfil activo (dev/qa/uat/prod) |
| `logging.level.ROOT` | `INFO` | Nivel de log |
| `management.endpoints.web.exposure.include` | `health, info, metrics` | Endpoints Actuator expuestos |

### 8.2 application-dev.properties (entorno dev)

| Propiedad | Valor | Descripcion |
|-----------|-------|-------------|
| `app.redis.host` | `${REDIS_HOST}` | Host de Redis |
| `app.redis.port` | `${REDIS_PORT}` | Puerto de Redis |
| `app.redis.timeout` | `${REDIS_TIMEOUT:5000}` | Timeout Redis (ms) |
| `app.rsa.key.public.output` | `${RSA_KEY_PUBLIC_OUTPUT}` | Clave publica RSA para encriptacion |
| `app.rsa.key.public.output-not.client` | `${NOT_CLIENT_RSA_KEY_PUBLIC_OUTPUT}` | Clave publica RSA (endpoints no-client) |
| `app.aes.key.password` | `${AES_KEY_PASSWORD}` | Password para encriptacion AES |
| `app.client.foh.client-id` | `${FOH_CLIENT_ID}` | Client ID OAuth2 privado |
| `app.client.foh.client-secret` | `${FOH_CLIENT_SECRET}` | Client Secret OAuth2 privado |
| `app.client.foh.grant-type` | `${FOH_GRANT_TYPE}` | Grant type OAuth2 |
| `app.public.foh.client-id` | `${FOH_PUBLIC_ID:a}` | Client ID OAuth2 publico |
| `app.public.foh.client-secret` | `${FOH_PUBLIC_SECRET:b}` | Client Secret OAuth2 publico |
| `app.public.foh.grant-type` | `${FOH_PUBLIC_TYPE:c}` | Grant type publico |
| `services-api.gateway.foh.base-url` | `${FOH_URL}` | URL base de la API FOH |
| `services-api.gateway.foh.connect-timeout` | `100` | Timeout de conexion (segundos) |
| `services-api.gateway.foh.read-timeout` | `100` | Timeout de lectura (segundos) |
| `services-api.gateway.foh.write-timeout` | `100` | Timeout de escritura (segundos) |
| `services-api.gateway.foh.max-request` | `100` | Max requests concurrentes OkHttp |
| `services-api.gateway.foh.channel-code` | `14` | Codigo de canal para FOH |

### 8.3 Flags de Cache

| Propiedad | Default | Descripcion |
|-----------|---------|-------------|
| `access-token-foh.flag` | `false` | Si `true`, usa TTL fijo (`fallback-ttl`); si `false`, usa `expires_in` del token |
| `access-token-foh.fallback-ttl` | `299` | TTL fijo en segundos cuando el flag esta activo |

---

## 9. Patrones y Librerias

### 9.1 Encriptacion RSA + AES (Doble Capa)

El servicio implementa encriptacion de doble capa para comunicarse con FOH:

1. **AES (simetrica):** Se genera un token aleatorio (`SymmetricTokenGenerator.getKey()`) que se usa para encriptar el body del request con `AES/CBC/PKCS5Padding`.
2. **RSA (asimetrica):** El token AES se encripta con la clave publica RSA de FOH (`RSA/ECB/PKCS1Padding`).
3. **Transmision:** Se envian ambos valores: `key-token` (token AES encriptado con RSA) y `data` (body encriptado con AES).

Esto protege las credenciales del cliente (documentType, documentNumber) en transito.

### 9.2 Cache Redis con TTL Dinamico

- **Clave por documento:** `{documentType}{documentNumber}` (ej: `DNI12345678`).
- **Clave por userId:** `token_foh_toh_private_{userId}`.
- **TTL dinamico:** Se usa el `expires_in` del token de FOH como TTL.
- **TTL fallback:** Flag `access-token-foh.flag=true` fuerza TTL fijo de 299 segundos.
- **Serializacion:** `GenericJackson2JsonRedisSerializer` para valores, `StringRedisSerializer` para claves.

### 9.3 Retrofit 3.0 + OkHttp

- Cliente HTTP declarativo via interfaces Java (`AuthFohClient`).
- `FormUrlEncoded` para endpoints de token (OAuth2 estandar).
- JSON body para endpoint de OTP.
- `OkHttp Dispatcher` con max 100 requests concurrentes.
- **SSL deshabilitado** (`SslDisable.getNotSslFactory()`, `hostnameVerifier -> true`).
- `LoggingInterceptor` y `RequestHeaderInterceptor` para observabilidad.

### 9.4 Ports & Adapters

- `AuthFohService` (input port) -> `AuthFohServiceImpl` (servicio).
- `AuthFohPort` (output port) -> `AuthFohAdapter` (adapter Retrofit).
- Permite sustituir la implementacion de FOH sin modificar la logica de negocio.

---

## 10. Mapeo a Migracion v3

### Estado: ELIMINADO como servicio independiente

En la arquitectura v3 (migration-proposal-v3.md), `us-gateway-auth-foh` **deja de existir como microservicio separado**.

### Razon de Eliminacion

1. **Punto unico de fallo:** Concentrar toda la autenticacion en un servicio genera un cuello de botella y un SPOF critico para todo el ecosistema.
2. **Hop extra innecesario:** Cada operacion requiere un salto de red adicional (MS -> auth-foh -> FOH) que agrega latencia (~5-15ms por hop).
3. **Acoplamiento fuerte:** Los 18 MS dependen de este servicio; si se despliega una version defectuosa, todo el ecosistema cae.

### Como se Reemplaza en v3

- **Foundation lib embebido:** Cada MS en v3 incluye la logica de autenticacion directamente en su Foundation lib.
- **Cache local (Caffeine L1 + Redis L2):** Cada MS mantiene su propio cache de tokens, eliminando la necesidad de un servicio centralizado.
- **Encriptacion directa:** Cada MS maneja su propia encriptacion RSA+AES contra FOH.
- **Eliminacion de OTP centralizado:** Los MS que necesitan OTP (bs-sip-toh-payments, bs-sip-toh-card-cvv-data, bs-sip-toh-card-change-pin) llaman directamente a `us-core-user` en lugar de pasar por este gateway.

### Endpoints Migrados

| Endpoint Actual | Destino v3 | Mecanismo |
|----------------|-----------|-----------|
| `POST /gateway/auth-foh` | Foundation lib de cada MS | Embebido internamente |
| `POST /gateway/auth-foh/user-id` | Foundation lib de cada MS | Embebido internamente |
| `POST /gateway/public-auth-foh` | Foundation lib de cada MS | Embebido internamente |
| `POST /gateway/v0/auth-foh/otp` | ux-payments, ux-card-data, ux-pin | Llamada directa a us-core-user |

---

## 11. Deuda Tecnica y Observaciones

### Critica

| # | Problema | Impacto | Prioridad |
|---|---------|---------|-----------|
| 1 | **Timeouts de 100 segundos** en connect/read/write | Un request bloqueado a FOH puede mantener un hilo ocupado por 100s, agotando el thread pool de Tomcat y propagando timeouts en cascada a todos los MS | CRITICA |
| 2 | **SSL completamente deshabilitado** (`hostnameVerifier -> true`, `SslDisable`) | Vulnerable a ataques MITM; no verifica certificados | CRITICA |
| 3 | **Sin circuit breaker** | Si FOH esta caido, este servicio sigue enviando requests indefinidamente, acumulando hilos bloqueados | ALTA |
| 4 | **Sin retry policy** | Fallos transitorios de red no se reintentan automaticamente | ALTA |

### Alta

| # | Problema | Impacto |
|---|---------|---------|
| 5 | **Redis Standalone** (sin sentinel ni cluster) | Sin alta disponibilidad; si Redis cae, se pierden todos los tokens cacheados y cada request genera una llamada a FOH |
| 6 | **Sin healthcheck a Redis** | No se monitorea la salud de la conexion a Redis |
| 7 | **Credenciales en variables de entorno sin rotacion** | Client ID/Secret de FOH no tienen mecanismo de rotacion automatica |
| 8 | **Log de datos sensibles** | `EncryptAuthFohService` loguea `clientInformation` (documentType + documentNumber) en texto plano |

### Media

| # | Problema | Impacto |
|---|---------|---------|
| 9 | **Sin metricas de cache** | No se registran hit/miss rates de Redis |
| 10 | **Clave RSA publica hardcoded** por entorno | Si FOH rota la clave, requiere redespliegue |
| 11 | **Dos claves RSA publicas** (`output` y `output-not.client`) sin documentacion sobre cuando usar cada una |
| 12 | **`EncryptAuthPublicFohService` existe pero no se usa** | Codigo muerto; la auth publica no encripta datos |

---

## 12. Referencias

| Documento | Seccion | Descripcion |
|-----------|---------|-------------|
| [technical-guide-as-is.md](../../technical-guide-as-is.md) | 5.2.1 | Ficha tecnica de us-gateway-auth-foh |
| [technical-guide-as-is.md](../../technical-guide-as-is.md) | 7.1 | Foundation lib y su dependencia con auth-foh |
| [technical-guide-as-is.md](../../technical-guide-as-is.md) | 8 | Analisis transversal del ecosistema |
| [migration-proposal-v3.md](../../migration-proposal-v3.md) | - | Propuesta v3: eliminacion de auth como servicio |
| [migration-proposal-v2.md](../../migration-proposal-v2.md) | - | Propuesta v2: referencia de patrones de cache |

### Archivos Fuente Clave

| Archivo | Proposito |
|---------|-----------|
| `AuthFohServiceImpl.java` | Logica principal: cache Redis + encriptacion + llamada a FOH |
| `AuthFohClient.java` | Interface Retrofit: define los 3 endpoints de FOH API |
| `AuthFohAdapter.java` | Adapter que conecta el port de salida con Retrofit |
| `EncryptAuthFohService.java` | Encriptacion RSA+AES de requests |
| `EncryptConfig.java` | Configuracion de algoritmos de encriptacion |
| `RedisConfig.java` | Configuracion de Jedis Standalone + RedisTemplate |
| `HttpClientConfig.java` | OkHttp con SSL deshabilitado y timeouts |
| `FohClientConfig.java` | Bean del cliente Retrofit para FOH |
