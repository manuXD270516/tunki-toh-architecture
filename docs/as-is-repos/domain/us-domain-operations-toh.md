# us-domain-operations-toh — Documento Tecnico

> **Ultima actualizacion:** 2026-03-09
> **Estado AS-IS** | Ecosistema Tarjeta OH (Tunki TOH)
> **Capa:** Domain | **Scope v3:** Absorbido por `bs-sip-toh-card-change-pin`

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-domain-operations-toh` |
| **groupId** | `pe.indigital.tunki.domian` |
| **version** | `1.0.0` |
| **Spring Boot** | 3.5.7 |
| **Spring Cloud** | 2025.0.0 |
| **Java** | 21 |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Virtual Threads** | Si (`spring.threads.virtual.enabled: true`) |
| **Circuit Breaker** | No |
| **Base Path** | `/domain/operation/toh/v1` |
| **Complejidad** | Baja (1 controller, 3 @Service, 1 endpoint) |

> **NOTA CRITICA:** El `groupId` contiene un typo: `domian` en lugar de `domain`. Este error se
> propaga al package base de toda la aplicacion Java (`pe.indigital.tunki.domian`). Ver Seccion 11.

---

## 2. Proposito y Contexto de Negocio

### 2.1 Funcion Principal

`us-domain-operations-toh` es el **servicio de dominio para cambio de PIN** de la Tarjeta de
Credito OH. Su responsabilidad es transformar la solicitud de cambio de PIN recibida desde la
capa UX (`us-ux-operations-toh`) al formato esperado por FOH (Financiera OH), aplicando:

1. **Ofuscacion del OTP ID** mediante firma JWT (ObfuscateJWT)
2. **Encriptacion del PIN** mediante AES/RSA (Encrypter + CouldEncrypt pattern)
3. **Envio al procesador FOH** via SipCardExecutor
4. **Validacion de respuesta FOH** via @FohResponseValidate

### 2.2 Feature SIP Asociada

- **SIP Feature #04:** Cambio de PIN
- El cambio de PIN requiere previamente una validacion OTP (gestionada en capa UX)
- La operacion es sensible: involucra datos criptograficos que no deben exponerse en logs

### 2.3 Posicion en la Cadena

```
[App Movil] --> [Apigee] --> [us-ux-operations-toh] --> [us-domain-operations-toh] --> [FOH API]
                                   (capa UX)                  (capa Domain)            (procesador)
```

Este servicio actua como **capa de transformacion criptografica** entre la capa UX y el
procesador financiero. No contiene logica de negocio compleja; su valor esta en el manejo
seguro de datos sensibles (PIN, OTP) y su transformacion al formato SIP/FOH.

---

## 3. Arquitectura Interna

### 3.1 Arbol de Paquetes

```
src/main/java/pe/indigital/tunki/domian/us_domain_operations_toh/    <-- TYPO: "domian"
|
|-- UsDomainOperationsTohApplication.java              # @SpringBootApplication (main)
|
|-- config/
|   |-- foundation/
|   |   |-- EncryptProperties.java                     # @ConfigurationProperties(prefix="app.encrypt")
|   |   |-- EncryptUtilConfig.java                     # Beans: RSA/AES encryption, EncryptUtil
|   |   |-- FoundationConfig.java                      # Beans: HttpExecutor, SipCardExecutor, Encrypter, ObfuscateJWT
|   |
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java              # HandlerInterceptor -> MDC logging headers
|   |
|   |-- utils/
|   |   |-- BuildRequest.java                          # @Service: construye SipCardHttpRequest
|   |   |-- RequestContextUtil.java                    # Utility: obtiene HttpServletRequest actual
|   |   |-- RequestHeadersEnum.java                    # Enum: 13 headers propagados (X-Transactional-Id, etc.)
|   |
|   |-- web/
|       |-- ApplicationConfig.java                     # PropertySourcesPlaceholderConfigurer
|       |-- CustomJsonSerializable.java                # @JsonComponent: validacion estricta de tipos JSON
|       |-- WebConfig.java                             # WebMvcConfigurer: registra RequestHeaderInterceptor
|
|-- controllers/
|   |-- PinController.java                             # @RestController: 1 endpoint POST /pin/change
|
|-- domain/
|   |-- pin_change/
|       |-- PinChangeRequest.java                      # DTO entrada: {otpId, pin}
|       |-- PinChangeResponse.java                     # DTO salida: {code, message}
|
|-- repositories/
|   |-- PinRepository.java                             # Interface: contrato de integracion FOH
|   |-- impl/
|   |   |-- PinRepositoryImpl.java                     # @Service + @FohResponseValidate: llama FOH
|   |-- domian/                                        <-- TYPO repetido: "domian"
|       |-- pin_change/
|           |-- EncryptBodyRequest.java                # Implementa CouldEncrypt (campos a encriptar)
|           |-- PinChangeFohEncryptRequest.java        # Wrapper: {jwt, encryptBodyRequest}
|           |-- PinChangeFohResponse.java              # DTO FOH: {codigo, mensaje}
|
|-- services/
    |-- PinService.java                                # Interface: contrato de servicio
    |-- impl/
    |   |-- PinServiceImpl.java                        # @Service: orquesta encrypt + repository
    |-- parser/
        |-- PinChangeParser.java                       # @UtilityClass: mapeo request/response
```

**Total:** 22 archivos Java (1 main, 6 config, 1 controller, 2 domain DTOs, 5 repository, 3 service)

### 3.2 Capas Internas

| Capa | Responsabilidad | Clases |
|------|----------------|--------|
| **Controller** | Recibe HTTP POST, delega a servicio | `PinController` |
| **Service** | Orquesta: ofuscacion JWT + encriptacion + llamada repo | `PinServiceImpl` |
| **Parser** | Mapeo entre DTOs de dominio y DTOs de FOH | `PinChangeParser` |
| **Repository** | Construye request SIP y ejecuta llamada HTTP a FOH | `PinRepositoryImpl`, `BuildRequest` |
| **Config** | Beans de encriptacion, HTTP client, interceptors | 6 clases config |

---

## 4. Diagrama de Flujo

### 4.1 Secuencia Principal: Cambio de PIN

```mermaid
sequenceDiagram
    participant UX as us-ux-operations-toh<br/>(Capa UX)
    participant DOM as us-domain-operations-toh<br/>(Este servicio)
    participant FOH as FOH API<br/>(Financiera OH)

    UX->>DOM: POST /domain/operation/toh/v1/pin/change<br/>{otpId, pin}

    Note over DOM: 1. RequestHeaderInterceptor<br/>captura headers en MDC

    Note over DOM: 2. PinServiceImpl.pinChange()

    DOM->>DOM: ObfuscateJWT.execute({otpId})<br/>Firma otpId como JWT con RSA private key

    DOM->>DOM: PinChangeParser.toPinChangeFohRequest()<br/>Crea EncryptBodyRequest{dataEncode: pin}

    DOM->>DOM: Encrypter.encrypt(encryptBodyRequest)<br/>AES_CBC_PKCS5 + RSA_ECB_PKCS1<br/>Encripta campo "dataEncode" (PIN)

    Note over DOM: 3. PinRepositoryImpl.pinChange()

    DOM->>DOM: BuildRequest.execute()<br/>Construye SipCardHttpRequest con<br/>headers propagados + Authorization Bearer

    DOM->>FOH: POST /tarjetas/v1/configuracion/resetearPin<br/>{jwt, encriptRequestBody: {tokenEncode, dataEncode}}

    FOH-->>DOM: {codigo: 0, mensaje: "OK"}

    Note over DOM: @FohResponseValidate<br/>Valida respuesta FOH

    DOM->>DOM: PinChangeParser.toPinChangeResponse()<br/>Mapea {codigo->code, mensaje->message}

    DOM-->>UX: {code: 0, message: "OK"}
```

### 4.2 Flujo de Encriptacion (Detalle)

```mermaid
flowchart TB
    subgraph "Entrada"
        PIN["pin (texto plano)"]
        OTP["otpId"]
    end

    subgraph "Transformacion Criptografica"
        JWT["ObfuscateJWT<br/>RSA Private Key<br/>otpId -> JWT firmado"]
        AES["SymmetricEncryption<br/>AES_CBC_PKCS5PADDING<br/>pin -> dataEncode (cifrado)"]
        RSA["AsymmetricEncryption<br/>RSA_ECB_PKCS1PADDING<br/>Genera tokenEncode"]
    end

    subgraph "Salida a FOH"
        REQ["PinChangeFohEncryptRequest<br/>{jwt, encriptRequestBody:<br/>{tokenEncode, dataEncode}}"]
    end

    OTP --> JWT
    PIN --> AES
    AES --> RSA
    JWT --> REQ
    RSA --> REQ

    style JWT fill:#ff6b6b,color:#fff
    style AES fill:#339af0,color:#fff
    style RSA fill:#339af0,color:#fff
```

---

## 5. Endpoints REST

### 5.1 Tabla de Endpoints

| # | Metodo | Path | Descripcion | Request Body | Response Body |
|---|--------|------|-------------|-------------|---------------|
| 1 | POST | `/domain/operation/toh/v1/pin/change` | Cambiar PIN de tarjeta | `PinChangeRequest` | `PinChangeResponse` |

**Total: 1 endpoint**

### 5.2 Contratos de Datos

**PinChangeRequest** (entrada desde UX):
```json
{
  "otpId": "string",
  "pin": "string"
}
```

**PinChangeResponse** (salida hacia UX):
```json
{
  "code": 0,
  "message": "string"
}
```

**PinChangeFohEncryptRequest** (enviado a FOH):
```json
{
  "jwt": "eyJhbGciOiJSUzI1NiJ9...",
  "encriptRequestBody": {
    "tokenEncode": "RSA-encrypted-AES-key",
    "dataEncode": "AES-encrypted-PIN"
  }
}
```

**PinChangeFohResponse** (recibido de FOH):
```json
{
  "codigo": 0,
  "mensaje": "string"
}
```

### 5.3 Headers Requeridos

Los siguientes headers son propagados por `RequestHeaderInterceptor` y usados por `BuildRequest`:

| Header | Uso | Requerido |
|--------|-----|-----------|
| `X-Transactional-Id` | Trazabilidad end-to-end (MDC) | Si |
| `X-Auth-FOH` | Token OAuth2 de FOH (se usa como Bearer) | Si |
| `X-User-Id` | Identificador del usuario (userId en SIP request) | Si |
| `X-Platform` | Plataforma (mapeado a `X-Plataform` para FOH) | Si |
| `X-App-Version` | Version de app (mapeado a `X-Version` para FOH) | Si |
| `access_token` | Token de acceso | No |
| `X-Role-Code` | Codigo de rol | No |
| `X-Application` | Aplicacion origen | No |
| `X-Device-Id` | ID del dispositivo | No |
| `X-Device-UUID` | UUID del dispositivo | No |
| `X-Device-Ip` | IP del dispositivo | No |
| `X-Model` | Modelo del dispositivo | No |
| `X-App-Config` | Configuracion de app | No |

> **Nota:** Existe un mapeo de headers con typo: `X-Platform` se renombra a `X-Plataform`
> (con 'a' en vez de 'o') para cumplir con el contrato FOH.

---

## 6. Dependencias Maven

### 6.1 Dependencias del Proyecto

| Dependencia | GroupId | Version | Proposito |
|-------------|---------|---------|-----------|
| `spring-boot-starter-web` | org.springframework.boot | 3.5.7 (parent) | Servidor HTTP embebido (Tomcat) |
| `spring-boot-starter-actuator` | org.springframework.boot | 3.5.7 (parent) | Health checks, metricas |
| `spring-boot-starter-test` | org.springframework.boot | 3.5.7 (parent) | Testing (scope: test) |
| `lombok` | org.projectlombok | (managed) | Generacion de boilerplate (optional) |
| `sip` | pe.indigital.toh.foundation | 3.3.0 | SipCardExecutor, SipCardHttpRequest, protocolo SIP |
| `encryption` | pe.indigital.toh.foundation | 3.3.0 | Encrypter, CouldEncrypt, AES/RSA crypto |
| `obfuscate` | pe.indigital.toh.foundation | 3.3.0 | ObfuscateJWT para firma JWT de datos sensibles |
| `foh-response-validator` | pe.indigital.toh.spring.utils | 3.17.0 | @FohResponseValidate (validacion respuestas FOH) |
| `exception-handler` | pe.indigital.toh.spring.utils | 3.17.0 | Manejo global de excepciones (modo SIMPLE) |
| `tunki-common` | pe.indigital.tunki.common | 1.5.0 | Utilidades compartidas Tunki |
| `tunki-encrypt-util` | pe.indigital.tunki.encrypt | 2.1.1 | Utilidades de encriptacion adicionales |
| `logstash-logback-encoder` | net.logstash.logback | 7.4 | Logging estructurado JSON para ELK/Logstash |

### 6.2 Plugins

| Plugin | Version | Proposito |
|--------|---------|-----------|
| `maven-compiler-plugin` | (managed) | Compilacion con Lombok annotation processor |
| `spring-boot-maven-plugin` | 3.5.7 | Empaquetado como fat JAR (excluye Lombok) |
| `jacoco-maven-plugin` | 0.8.11 | Cobertura de codigo (excluye: MainApplication, config, constants) |

### 6.3 Repositorios Maven

- **BackendArtifactsInDigitalpePro:** Azure DevOps Artifacts (librerias internas)
  - URL: `https://pkgs.dev.azure.com/InDigitalpe/_packaging/BackendArtifactsInDigitalpePro@Local/maven/v1`

---

## 7. Integraciones

### 7.1 Mapa de Integraciones

```mermaid
graph LR
    subgraph "Upstream (quien lo llama)"
        UX["us-ux-operations-toh<br/>(Capa UX)"]
    end

    subgraph "us-domain-operations-toh"
        CTRL["PinController"]
        SVC["PinServiceImpl"]
        REPO["PinRepositoryImpl"]
    end

    subgraph "Downstream (a quien llama)"
        FOH["FOH API<br/>apis-saas-qas.financieraoh.local"]
    end

    UX -->|POST /domain/operation/toh/v1/pin/change| CTRL
    CTRL --> SVC
    SVC --> REPO
    REPO -->|POST /tarjetas/v1/configuracion/resetearPin| FOH

    style FOH fill:#ff6b6b,color:#fff
    style UX fill:#339af0,color:#fff
```

### 7.2 Detalle de Integraciones

| Direccion | Servicio | Protocolo | Path | Metodo |
|-----------|----------|-----------|------|--------|
| **Upstream** | us-ux-operations-toh | HTTP/REST | `/domain/operation/toh/v1/pin/change` | POST |
| **Downstream** | FOH API | HTTPS/SIP | `/tarjetas/v1/configuracion/resetearPin` | POST |

### 7.3 Integraciones Indirectas (via Foundation Services)

A diferencia de otros servicios domain, `us-domain-operations-toh` **NO** usa la foundation
library `foundation-toh-spring-boot-httpclient`. En su lugar, usa directamente:

- **SipCardExecutor** (de la libreria `sip` 3.3.0): ejecuta requests HTTP con protocolo SIP
- **HttpExecutor** (de `sip`): HTTP client con SSL configurado (`Factory.createHttpClientWithSsl(10, true)`)

Esto significa que **NO hay auto-auth ni cache de token OAuth2 via foundation**. El token de
autenticacion FOH llega como header `X-Auth-FOH` desde la capa UX y se propaga directamente
como `Authorization: Bearer`.

### 7.4 Timeouts

| Componente | Valor | Observacion |
|------------|-------|-------------|
| HttpClient SSL | `connectTimeout: 10s` | Configurado en `Factory.createHttpClientWithSsl(10, true)` |
| Read/Write Timeout | **No configurado explicitamente** | Depende del default del HTTP client |

> **Riesgo:** No hay timeout explicito de lectura/escritura para la llamada a FOH. En el
> ecosistema general, los servicios domain tienen timeouts de hasta 100s. Sin circuit breaker,
> una respuesta lenta de FOH bloquea el virtual thread indefinidamente.

---

## 8. Configuracion

### 8.1 application.yml — Propiedades Principales

| Propiedad | Valor Default | Variable de Entorno | Proposito |
|-----------|---------------|---------------------|-----------|
| `spring.application.name` | `us-gateway-cmd-toh-apigee-private` | - | **NOTA:** Nombre incorrecto (copy-paste) |
| `spring.profiles.active` | - | `APP_ENVIRONMENT` | Perfil activo (dev/qas/prd) |
| `spring.threads.virtual.enabled` | `true` | - | Virtual threads habilitados |
| `server.port` | `8080` | `APP_PORT` | Puerto del servidor |
| `services-api.gateway.foh.base-url` | `https://apis-saas-qas.financieraoh.local/` | `FOH_URL` | URL base FOH API |
| `services-api.gateway.foh.client-id` | `947778b9-407e-3d17-b9dc-00044b2b8976` | `CLIENT_TOH` | API key para FOH |
| `services-api.gateway.foh.channel-code` | `14` | - | Codigo de canal (fijo) |
| `jwt.private-key` | (Base64 RSA key) | `JWT_PRIVATE_KEY` | Clave privada RSA para firma JWT |
| `jwt.sanitize` | `true` | `JWT_SANITIZE_KEY` | Sanitizar formato PEM |
| `app.encrypt.aes-password` | `drowssapdrowssap` | `ENCRYPT_AES_PASSWORD` | Password AES (16 chars) |
| `app.encrypt.rsa-public-key` | (Base64 X.509 cert) | `ENCRYPT_RSA_PUBLIC_KEY` | Certificado RSA publico |
| `app.encrypt.rsa-private-key-password` | `1xw2gY6c5RRde457u` | `ENCRYPT_RSA_PRIVATE_KEY_PASSWORD` | Password clave privada RSA |
| `toh.exception-handler.response-type` | `SIMPLE` | - | Tipo de respuesta de error (no UX) |
| `logging.level.ROOT` | `INFO` | - | Nivel de logging |

### 8.2 Configuracion GCP (Presente pero no utilizada)

El `application.yml` incluye configuracion de GCP Pub/Sub que parece ser un **artefacto de
copy-paste** del servicio `us-gateway-cmd-toh-apigee-private`:

| Propiedad | Observacion |
|-----------|-------------|
| `gcp.credentials` | No usada por este servicio |
| `gcp.project-id` | No usada por este servicio |
| `queue.subscription.*` | No usada — no hay consumo de Pub/Sub |
| `queue.debit-payment-notification-subscription` | No aplica a operaciones de PIN |

### 8.3 Configuracion Foundation (Redis + Core Services)

| Propiedad | Valor Default | Variable de Entorno | Observacion |
|-----------|---------------|---------------------|-------------|
| `foundation.services-api.core-customer` | `http://us-core-customer-service:8080` | `CORE_CUSTOMER` | **No usado** por este servicio |
| `foundation.services-api.gateway-auth` | `http://us-gateway-auth-foh-service:8080` | `GATEWAY_AUTH` | **No usado** por este servicio |
| `foundation.redis.host` | `localhost` | `REDIS_HOST` | **No usado** (no hay cache) |
| `foundation.redis.port` | `6379` | `REDIS_PORT` | **No usado** (no hay cache) |

> **Deuda Tecnica:** Mas del 50% de la configuracion en `application.yml` corresponde a
> propiedades copiadas de otro servicio que no son utilizadas por `us-domain-operations-toh`.

### 8.4 Actuator

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics
```

Solo expone los endpoints basicos: `/actuator/health`, `/actuator/info`, `/actuator/metrics`.

---

## 9. Patrones y Librerias

### 9.1 Patron SIP (SipCardExecutor)

El servicio usa el patron **SIP** (Secure Integration Protocol) para comunicarse con FOH:

1. `BuildRequest` construye un `SipCardHttpRequest` con:
   - `userId`: extraido del header `X-User-Id`
   - `baseUrl`: URL base de FOH
   - `path`: `/tarjetas/v1/configuracion/resetearPin`
   - `method`: `POST`
   - `body`: objeto con datos encriptados
   - `ignorePrivateToken`: `true` (no usa token privado SIP)
   - `headers`: headers propagados + Authorization Bearer + codigo-canal + x-api-key

2. `SipCardExecutor.execute()` envia el request HTTP y deserializa la respuesta

### 9.2 Patron CouldEncrypt (Encriptacion de Campos)

El DTO `EncryptBodyRequest` implementa la interface `CouldEncrypt`:

```java
public class EncryptBodyRequest implements CouldEncrypt {
    private String token;       // tokenEncode -> clave AES cifrada con RSA
    private String dataEncode;  // PIN cifrado con AES

    @Override
    public List<String> encryptFields() {
        return List.of("dataEncode");  // campos a encriptar
    }
}
```

El `Encrypter` procesa los campos declarados en `encryptFields()`:
1. Genera una clave simetrica AES aleatoria
2. Cifra el campo `dataEncode` (PIN) con AES_CBC_PKCS5PADDING
3. Cifra la clave AES con RSA_ECB_PKCS1PADDING (clave publica)
4. Asigna la clave cifrada a `tokenEncode`

### 9.3 ObfuscateJWT (Firma de OTP ID)

El `otpId` recibido se firma como JWT usando RSA private key:

```java
obfuscateJWT.execute(Map.of("otpId", otpId))
// Resultado: JWT firmado con claims {otpId: "..."}
```

Esto protege el OTP ID durante el transito hacia FOH, asegurando que no pueda ser
manipulado. La clave privada RSA se configura como Base64 en `jwt.private-key`.

### 9.4 @FohResponseValidate

La anotacion `@FohResponseValidate` en `PinRepositoryImpl` activa un aspecto (AOP) que
valida automaticamente la respuesta de FOH:
- Verifica el codigo de respuesta
- Lanza excepciones apropiadas si FOH retorna error
- Parte de la libreria `foh-response-validator` v3.17.0

### 9.5 Exception Handler (Modo SIMPLE)

Configurado con `toh.exception-handler.response-type: SIMPLE`:
- A diferencia del modo `UX` (usado por capas UX), el modo `SIMPLE` retorna respuestas
  de error sin formateo para frontend
- Apropiado para una capa domain que es consumida por otro microservicio, no por el app movil

### 9.6 CustomJsonSerializable (Validacion Estricta de Tipos)

El servicio implementa deserializadores JSON personalizados:
- **StringDeserializer:** Rechaza numeros y booleanos cuando se espera un String
- **IntegerDeserializer:** Solo acepta valores `VALUE_NUMBER_INT` para Integer

Esto previene ataques de type confusion y asegura contratos de datos estrictos.

### 9.7 RequestHeaderInterceptor (MDC Logging)

Interceptor HTTP que captura los 13 headers definidos en `RequestHeadersEnum` y los inyecta
en el MDC (Mapped Diagnostic Context) de SLF4J. Esto permite trazabilidad completa de cada
request en los logs estructurados (via `logstash-logback-encoder`).

---

## 10. Mapeo a Migracion v3

### 10.1 Destino en v3

| AS-IS | v3 Target | Accion |
|-------|-----------|--------|
| `us-domain-operations-toh` | `bs-sip-toh-card-change-pin` | **Absorbido** — la capa domain se elimina |

En la arquitectura v3, la capa domain intermedia desaparece. El nuevo microservicio `bs-sip-toh-card-change-pin`
integra directamente con FOH, absorbiendo toda la logica de transformacion y encriptacion
que actualmente reside en `us-domain-operations-toh`.

### 10.2 Que se Migra a ux-pin

| Componente Actual | Destino en ux-pin |
|-------------------|-------------------|
| Logica de encriptacion AES/RSA | Se mantiene internamente en ux-pin |
| ObfuscateJWT (firma OTP ID) | Se mantiene; OTP se gestiona directamente contra us-core-user |
| SipCardExecutor + BuildRequest | Reemplazado por integracion directa HTTP con FOH |
| @FohResponseValidate | Se reemplaza por validacion integrada en el nuevo MS |
| PinChangeParser (mapeo DTOs) | Se simplifica al unificar capas UX + Domain |

### 10.3 Que se Elimina

| Componente | Razon de Eliminacion |
|------------|---------------------|
| Endpoint `/domain/operation/toh/v1/pin/change` | Ya no hay capa domain separada |
| Propagacion de headers UX -> Domain | Se elimina el hop intermedio |
| Configuracion duplicada (GCP, Redis, foundation) | No aplica en MS unificado |
| Package `domian` con typo | Corregido a `domain` en nuevo proyecto |

### 10.4 Impacto en la Cadena

**AS-IS (3 hops):**
```
App -> Apigee -> us-ux-operations-toh -> us-domain-operations-toh -> FOH
```

**v3 (2 hops):**
```
App -> Apigee -> ux-pin -> FOH
```

Se elimina 1 hop de red, reduciendo latencia y puntos de fallo.

### 10.5 Timeline v3

Segun el plan de migracion v3, `bs-sip-toh-card-change-pin` se implementa en la **Fase 3 (Negocio)**, semanas
19-26 del cronograma de 34 semanas.

---

## 11. Deuda Tecnica

### 11.1 Inventario de Deuda

| # | Hallazgo | Severidad | Detalle |
|---|----------|-----------|---------|
| 1 | **Typo en package name: `domian`** | Alta | El groupId `pe.indigital.tunki.domian` y todo el arbol de paquetes usan `domian` en vez de `domain`. Afecta groupId Maven, package base, y subdirectorios `repositories/domian/`. Imposible corregir sin refactoring completo. |
| 2 | **Nombre de aplicacion incorrecto** | Media | `spring.application.name: us-gateway-cmd-toh-apigee-private` es copy-paste de otro servicio. Debe ser `us-domain-operations-toh`. Afecta service discovery, metricas y logs. |
| 3 | **Sin circuit breaker** | Alta | No hay Resilience4j ni ningun patron de proteccion. Si FOH responde lento o falla, este servicio propaga el problema hacia arriba sin proteccion. Solo 1 de 18 servicios tiene CB. |
| 4 | **Configuracion no utilizada** | Media | GCP Pub/Sub, Redis, core-customer, gateway-auth: todas estas propiedades estan definidas pero no se usan. Aumenta confusing y riesgo de misconfiguracion. |
| 5 | **Credenciales como defaults en YML** | Alta | AES password (`drowssapdrowssap`), RSA private key (Base64 completa), y RSA key password (`1xw2gY6c5RRde457u`) estan como valores default. Se sobreescriben via env vars en produccion, pero el riesgo de exposicion en desarrollo/QA es real. |
| 6 | **Sin timeout explicito de lectura** | Alta | `Factory.createHttpClientWithSsl(10, true)` configura connect timeout de 10s pero no define read/write timeout. Un request a FOH podria bloquear indefinidamente. |
| 7 | **Encriptacion en capa domain** | Baja | La logica de encriptacion RSA/AES reside en la capa domain. En v3, esta logica se movera al MS unificado. No es un problema per se, pero la separacion de esta logica en una capa aparte no agrega valor suficiente. |
| 8 | **Header mapping con typo** | Baja | `X-Platform` se mapea a `X-Plataform` (typo espanol/ingles). Esto es intencional segun el contrato FOH, pero genera confusion. |
| 9 | **No hay @Valid ni Bean Validation** | Media | El `PinChangeRequest` no tiene anotaciones de validacion (`@NotNull`, `@NotBlank`). Un request vacio llegaria hasta la capa de encriptacion antes de fallar. |
| 10 | **Sin Spring Security** | Media | Como todos los servicios del ecosistema, la seguridad esta delegada completamente a Apigee. No hay autenticacion/autorizacion a nivel de servicio. |

### 11.2 Metricas de Complejidad

| Metrica | Valor |
|---------|-------|
| Archivos Java | 22 |
| Controllers | 1 |
| @Service classes | 3 (PinServiceImpl, PinRepositoryImpl, BuildRequest) |
| Endpoints | 1 |
| Integraciones externas | 1 (FOH API) |
| Lineas de codigo estimadas | ~350 |
| Dependencias directas | 11 |
| Configuracion no utilizada | ~40% del application.yml |

---

## 12. Referencias

### 12.1 Documentos del Ecosistema

| Documento | Ruta Relativa | Seccion Relevante |
|-----------|---------------|-------------------|
| Guia Tecnica AS-IS | [technical-guide-as-is.md](../../technical-guide-as-is.md) | Seccion 5.3.2 (us-domain-operations-toh) |
| Guia Tecnica AS-IS | [technical-guide-as-is.md](../../technical-guide-as-is.md) | Seccion 7 (Patrones Comunes) |
| Guia Tecnica AS-IS | [technical-guide-as-is.md](../../technical-guide-as-is.md) | Seccion 8 (Hallazgos Criticos) |
| Propuesta Migracion v3 | [migration-proposal-v3.md](../../migration-proposal-v3.md) | ux-pin (Negocio, Fase 3) |
| Doc Domain Details | [us-domain-details-toh.md](./us-domain-details-toh.md) | Servicio hermano en capa domain |

### 12.2 Servicios Relacionados

| Servicio | Relacion | Doc |
|----------|----------|-----|
| `us-ux-operations-toh` | Upstream (capa UX que llama a este servicio) | repos/ux/ |
| `us-gateway-auth-foh` | Provee token OAuth2 FOH (indirecto, via header) | repos/gateway/ |
| FOH API | Downstream (procesador financiero Financiera OH) | Externo |

### 12.3 Librerias Foundation

| Libreria | Version | Doc/Repo |
|----------|---------|----------|
| `sip` | 3.3.0 | Azure DevOps Artifacts (pe.indigital.toh.foundation) |
| `encryption` | 3.3.0 | Azure DevOps Artifacts (pe.indigital.toh.foundation) |
| `obfuscate` | 3.3.0 | Azure DevOps Artifacts (pe.indigital.toh.foundation) |
| `foh-response-validator` | 3.17.0 | Azure DevOps Artifacts (pe.indigital.toh.spring.utils) |
| `exception-handler` | 3.17.0 | Azure DevOps Artifacts (pe.indigital.toh.spring.utils) |
| `tunki-common` | 1.5.0 | Azure DevOps Artifacts (pe.indigital.tunki.common) |
| `tunki-encrypt-util` | 2.1.1 | Azure DevOps Artifacts (pe.indigital.tunki.encrypt) |
