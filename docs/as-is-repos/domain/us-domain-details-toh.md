# us-domain-details-toh - Documento Tecnico

> **Ultima actualizacion:** 2026-03-09
> **Categoria:** Capa Domain - Datos PCI-DSS de Tarjeta
> **Estado:** AS-IS (sera absorbido en migracion v3)

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-domain-details-toh` |
| **groupId** | `pe.indigital.tunki` |
| **version** | `1.0.0` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Virtual Threads** | Habilitado (`spring.threads.virtual.enabled: true`) |
| **Base Path** | `/domain/detail/toh/v1/card` |
| **Controllers** | 1 |
| **@Service classes** | 3 (CardDataServiceImpl, CardRepositoryImpl, FohHeadersUtil) |
| **Endpoints** | 1 |
| **Complejidad** | Baja (1 endpoint) / Alta (seguridad criptografica) |
| **Repositorio Azure DevOps** | InDigitalpe |
| **Branch principal** | `master` |

---

## 2. Proposito y Contexto de Negocio

### Funcion Principal

`us-domain-details-toh` es el servicio de dominio responsable de manejar los **datos PCI-DSS mas sensibles** del ecosistema Tarjeta OH: numero de tarjeta completo, CVV2 y fecha de expiracion. Es el **unico servicio** en toda la arquitectura que realiza la operacion completa de:

1. **Desencriptacion** de datos provenientes del core FOH (Financiera OH)
2. **Re-encriptacion** con la clave publica del cliente usando RSA+AES
3. **Firma JWT** del payload para garantizar integridad

### Features SIP Asociadas

| Feature | Descripcion | Flujo |
|---------|-------------|-------|
| **SIP #05** | Ver datos de tarjeta (numero, CVV, expiracion) | UX -> Domain -> FOH |
| **SIP #06** | Datos de tarjeta para operaciones | UX -> Domain -> FOH |

### Principio de Seguridad

Los datos sensibles de tarjeta **NUNCA se cachean** en ningun nivel (ni Redis, ni memoria). Cada solicitud ejecuta el flujo completo de desencriptacion/re-encriptacion. El TTL de 300 segundos (5 minutos) se refiere al tiempo de validez del token de respuesta en el lado del cliente, no a un cache interno.

### Flujo de Negocio

El usuario en la app SIP solicita ver los datos de su tarjeta. Despues de validar el OTP en la capa UX (`us-ux-details-toh`), la solicitud llega a este servicio domain que:
- Construye un JWT con el payload (otpId, digitos de tarjeta, si es principal)
- Envia el JWT firmado a la API FOH `/tarjetas/v1/tarjetas/verTarjeta`
- Recibe los datos encriptados de FOH
- Desencripta usando AES+RSA con las claves privadas configuradas
- Re-encripta los campos sensibles (number, expirationDate, cvv2) con la clave publica del cliente
- Retorna el objeto CardData con token de encriptacion y TTL

---

## 3. Arquitectura Interna

### Arbol de Paquetes (codigo fuente real)

```
pe.indigital.tunki.us_domain_details_toh/
|
|-- UsDomainDetailsTohApplication.java          # Main Spring Boot Application
|
|-- config/
|   |-- aop/
|   |   |-- FohResponseValidate.java            # Annotation custom para validacion AOP
|   |   |-- FohResponseValidateAspect.java      # Aspect que intercepta respuestas FOH
|   |
|   |-- foundation/
|   |   |-- EncryptProperties.java              # @ConfigurationProperties(prefix="app.encrypt.details")
|   |   |-- EncryptUtilConfig.java              # Beans: RSA, AES, EncryptUtil, HexadecimalUtility
|   |   |-- FoundationConfig.java               # Beans: HttpExecutor, SipCardExecutor, Decrypter, Encrypter, ObfuscateJWT
|   |
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java       # MDC logging con headers de request
|   |
|   |-- web/
|       |-- ApplicationConfig.java              # PropertySourcesPlaceholderConfigurer
|       |-- CustomJsonSerializable.java         # Deserializadores estrictos (String, Integer)
|       |-- WebConfig.java                      # Registra RequestHeaderInterceptor en /**
|
|-- controller/
|   |-- CardDataController.java                 # REST controller - 1 endpoint POST
|
|-- domain/
|   |-- model/
|       |-- CardData.java                       # Response model (implements CouldEncrypt)
|       |-- CardDataRequest.java                # Request model (otpId, cardDigits, mainCard)
|
|-- repository/
|   |-- CardsRepository.java                    # Interface del repositorio
|   |-- domain/
|   |   |-- CardDataEncrypt.java                # Modelo FOH encriptado (implements CouldDecrypt)
|   |   |-- CardDataFoh.java                    # Modelo datos tarjeta desencriptados de FOH
|   |   |-- CardDataFohPayload.java             # Payload para JWT (otpId, digitosTarjeta, principal)
|   |   |-- CardDataFohRequest.java             # Record con JWT string para enviar a FOH
|   |   |-- CardFohResponse.java                # Record respuesta FOH (codigo, mensaje, data)
|   |-- impl/
|       |-- CardRepositoryImpl.java             # Implementacion: SipCardExecutor + ObfuscateJWT
|
|-- service/
|   |-- CardDataService.java                    # Interface del servicio
|   |-- impl/
|   |   |-- CardDataServiceImpl.java            # Logica: decrypt FOH -> parse -> encrypt cliente
|   |-- parser/
|       |-- CardDataParser.java                 # Mappers: toCardData, toCardDataFohPayload
|
|-- utils/
    |-- Constants.java                          # Headers adicionales (X-Transactional-Id, x-platform, etc.)
    |-- FohHeadersUtil.java                     # Construye headers para FOH (Authorization, codigo-canal, api-key)
    |-- FohResponseValidateHandler.java         # Validacion custom de respuesta FOH (codigo/mensaje)
    |-- exception/
        |-- ApiExceptionHandler.java            # @ControllerAdvice para HttpClientException
        |-- ApiResponseError.java               # DTO de error (code, message)
```

**Total de archivos Java:** 28 (incluyendo Application class)

---

## 4. Diagrama de Flujo

```mermaid
sequenceDiagram
    participant UX as us-ux-details-toh<br/>(Capa UX)
    participant DOM as us-domain-details-toh<br/>(Este Servicio)
    participant FOH as FOH API<br/>(apis.tarjetaoh.com.pe)

    Note over UX: Post-validacion OTP<br/>Feature SIP #05/#06

    UX->>DOM: POST /domain/detail/toh/v1/card/data<br/>{otpId, cardDigits, mainCard}<br/>Headers: X-User-Id, X-Auth-FOH, X-Transactional-Id

    Note over DOM: 1. CardDataController recibe request

    DOM->>DOM: CardDataServiceImpl.getData()
    DOM->>DOM: CardRepositoryImpl.getDataCard()

    Note over DOM: 2. Construye JWT firmado<br/>ObfuscateJWT.execute(payload)<br/>payload = {otpId, digitosTarjeta, principal}

    DOM->>DOM: buildEncryptedBody()<br/>CardDataFohRequest{jwt: "...signed JWT..."}

    Note over DOM: 3. Prepara headers FOH<br/>Authorization: Bearer {X-Auth-FOH}<br/>codigo-canal: 14<br/>x-api-key: {apiKey}

    DOM->>FOH: POST /tarjetas/v1/tarjetas/verTarjeta<br/>{jwt: "..."}
    FOH-->>DOM: {codigo: 0, mensaje: "OK",<br/>data: {tokenEncode, dataEncode}}

    Note over DOM: 4. AOP @FohResponseValidate<br/>Valida codigo != -1, 999, >=1

    DOM->>DOM: 5. Decrypter.decrypt(data)<br/>AES+RSA desencriptacion<br/>CardDataEncrypt -> CardDataFoh

    DOM->>DOM: 6. CardDataParser.toCardData()<br/>Mapea campos FOH a modelo interno

    DOM->>DOM: 7. Encrypter.encrypt(cardData)<br/>Re-encripta: number, expirationDate, cvv2<br/>con clave publica RSA del cliente

    DOM-->>UX: CardData {<br/>  number: "encrypted",<br/>  expirationDate: "encrypted",<br/>  cvv2: "encrypted",<br/>  modality: "plain",<br/>  token: "encryptToken",<br/>  ttl: 300<br/>}
```

---

## 5. Endpoints REST

| # | Metodo | Path Completo | Descripcion | Request Body | Response | Auth |
|---|--------|---------------|-------------|--------------|----------|------|
| 1 | POST | `/domain/detail/toh/v1/card/data` | Obtener datos de tarjeta encriptados para el cliente | `CardDataRequest` | `CardData` | Header X-Auth-FOH |

### Request: CardDataRequest

```json
{
  "otpId": "string - ID de validacion OTP",
  "cardDigits": "string - ultimos digitos de tarjeta",
  "mainCard": "boolean - si es tarjeta principal"
}
```

### Response: CardData

```json
{
  "number": "string - numero de tarjeta (re-encriptado RSA+AES)",
  "expirationDate": "string - fecha expiracion (re-encriptado)",
  "cvv2": "string - CVV2 (re-encriptado)",
  "modality": "string - modalidad de tarjeta (texto plano)",
  "token": "string - token de encriptacion para desencriptar en cliente",
  "ttl": 300
}
```

### Campos Encriptados en Respuesta

La clase `CardData` implementa `CouldEncrypt` y declara los siguientes campos para re-encriptacion automatica:
- `expirationDate`
- `cvv2`
- `number`

El campo `modality` y `ttl` se retornan en texto plano.

### Nota sobre @CrossOrigin

El controller tiene `@CrossOrigin(origins = "*")` habilitado para GET y POST. Esto es una configuracion permisiva que deberia revisarse en produccion (la seguridad se delega a Apigee).

---

## 6. Dependencias Maven

### Parent

| Grupo | Artefacto | Version |
|-------|-----------|---------|
| org.springframework.boot | spring-boot-starter-parent | 3.5.7 |

### Dependencias Principales

| Grupo | Artefacto | Version | Proposito |
|-------|-----------|---------|-----------|
| org.springframework.boot | spring-boot-starter-web | (parent) | Web MVC, Tomcat embebido |
| org.springframework.boot | spring-boot-starter-validation | (parent) | Bean Validation (Jakarta) |
| org.springframework.boot | spring-boot-starter-aop | (parent) | AOP para @FohResponseValidate |
| org.projectlombok | lombok | (parent) | Generacion de codigo |
| pe.indigital.toh.foundation | lib-foundation-toh | 1.2.5 | Biblioteca foundation: SipCardExecutor, Encrypter, Decrypter, ObfuscateJWT, HttpExecutor |
| pe.indigital.tunki.encrypt | tunki-encrypt-util | 2.1.1 | Utilidades de encriptacion: HexadecimalUtility |
| io.jsonwebtoken | jjwt | 0.12.1 | JSON Web Token (firma/verificacion) |
| pe.indigital.tunki.common | tunki-common | 1.5.0 | Utilidades comunes Tunki |

### Plugins

| Plugin | Version | Proposito |
|--------|---------|-----------|
| maven-compiler-plugin | (parent) | Compilacion con Lombok annotation processor |
| spring-boot-maven-plugin | (parent) | Empaquetado Spring Boot (excluye Lombok) |
| jacoco-maven-plugin | 0.8.11 | Cobertura de codigo (excluye: MainApplication, Test, config, Constants) |

### Repositorio Maven Privado

- **Azure DevOps Artifacts:** `https://pkgs.dev.azure.com/InDigitalpe/_packaging/BackendArtifactsInDigitalpePro@Local/maven/v1`

### Nota sobre Dependencias Ausentes

A diferencia de otros servicios del ecosistema, este servicio **NO incluye**:
- `spring-boot-starter-actuator` - Sin health checks expuestos (pero yml configura management endpoints)
- `exception-handler` - Implementa su propio `ApiExceptionHandler` en lugar de usar la libreria compartida
- `foh-response-validator` - Implementa su propia validacion AOP en lugar de usar la libreria compartida
- `logstash-logback-encoder` - Sin logging estructurado JSON

---

## 7. Integraciones

### Upstream (quien llama a este servicio)

| Servicio Caller | Metodo | Contexto |
|-----------------|--------|----------|
| `us-ux-details-toh` | POST /domain/detail/toh/v1/card/data | Despues de validacion OTP, solicita datos de tarjeta |

### Downstream (a quien llama este servicio)

| Servicio/API | URL Base | Endpoint | Protocolo | Proposito |
|--------------|----------|----------|-----------|-----------|
| **FOH API** | `https://apis.tarjetaoh.com.pe/qas/` | `/tarjetas/v1/tarjetas/verTarjeta` | HTTPS + JWT | Obtener datos encriptados de tarjeta |
| **us-core-customer-service** | `http://us-core-customer-service:8080` | (via foundation lib) | HTTP interno | Resolucion de customer ID |
| **us-gateway-auth-foh-service** | `http://us-gateway-auth-foh-service:8080` | (via foundation lib) | HTTP interno | Token OAuth2 para FOH |

### Configuracion de Integracion FOH

| Parametro | Valor | Variable de Entorno |
|-----------|-------|---------------------|
| Base URL | `https://apis.tarjetaoh.com.pe/qas/` | `FOH_URL` |
| Canal | 14 | (hardcoded en config) |
| API Key | `jTEwCz6tepE2HiYLWqGXuOG37Ge8jcOrALfuomCOxrz0sOAN` | `CLIENT_TOH` |

### Timeouts

| Componente | Timeout | Observacion |
|------------|---------|-------------|
| HttpExecutor (SSL) | 10s | `Factory.createHttpClientWithSsl(10, true)` |
| Foundation lib (core-customer, auth) | Default foundation | No configurado explicitamente |

### Redis (Foundation)

| Parametro | Valor Default | Variable |
|-----------|---------------|----------|
| Host | `localhost` | `REDIS_HOST` |
| Port | `6379` | `REDIS_PORT` |

> Redis se usa solo para cache del token OAuth2 de FOH via foundation lib, **NO** para cachear datos de tarjeta.

---

## 8. Configuracion

### application.yml - Secciones Criticas

#### Encriptacion (PCI-DSS)

```yaml
app:
  encrypt:
    details:
      aes-password: ${ENCRYPT_AES_PASSWORD:drowssapdrowssap}
      rsa-public-key: ${ENCRYPT_RSA_PUBLIC_KEY:<base64_cert>}
      rsa-private-key: ${ENCRYPT_RSA_PRIVATE_KEY:<base64_private_key>}
      rsa-private-key-password: ${ENCRYPT_RSA_PRIVATE_KEY_PASSWORD:1xw2gY6c5RRde457u}
```

**ALERTA DE SEGURIDAD:** Las claves RSA y AES tienen valores default en el YAML. Aunque se sobreescriben con variables de entorno en produccion, tener defaults criptograficos en el codigo fuente es un riesgo PCI-DSS.

#### JWT

```yaml
jwt:
  private-key: ${JWT_PRIVATE_KEY:<base64_pkcs8_key>}
  sanitize: ${JWT_SANITIZE_KEY:true}
```

La clave privada JWT se usa para firmar los payloads que se envian a FOH. El flag `sanitize` limpia el formato PEM antes de parsear.

#### Card Details TTL

```yaml
card-details:
  ttl: ${CARD_DETAIL_TTL:300}
```

TTL de 300 segundos (5 minutos) para la validez de los datos de tarjeta en el lado del cliente.

#### Virtual Threads

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

Habilitado. Todas las requests se procesan en virtual threads de Java 21.

#### Management Endpoints

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics
```

> **Nota:** Se configuran endpoints de management pero **no** se incluye `spring-boot-starter-actuator` en el pom.xml, por lo que estos endpoints no estarian disponibles.

---

## 9. Patrones y Librerias

### 9.1 Patron de Encriptacion Doble (Decrypt-Reencrypt)

Este servicio implementa un patron de encriptacion unico en el ecosistema:

1. **Decrypt FOH:** Los datos llegan encriptados desde FOH con las claves del servidor. Se usa `Decrypter` (de `lib-foundation-toh`) que internamente aplica AES-CBC-PKCS5Padding para el contenido y RSA-ECB-PKCS1Padding para la clave simetrica.

2. **Re-encrypt Cliente:** Los datos desencriptados se re-encriptan con `Encrypter` usando la clave publica RSA del cliente (certificado X.509), generando un nuevo token simetrico.

### 9.2 Flujo Criptografico Detallado

```
FOH Response:
  {tokenEncode: "RSA(aes_key)", dataEncode: "AES(json_datos)"}
       |
       v
  Decrypter.decrypt() --> RSA_decrypt(tokenEncode) = aes_key
                      --> AES_decrypt(dataEncode, aes_key) = json_datos
       |
       v
  ObjectMapper.readValue(json_datos, CardDataFoh.class)
       |
       v
  CardDataParser.toCardData() --> CardData{number, expDate, cvv2, modality, ttl}
       |
       v
  Encrypter.encrypt(cardData) --> Genera nuevo aes_key_client
                              --> AES_encrypt(number, aes_key_client)
                              --> AES_encrypt(expDate, aes_key_client)
                              --> AES_encrypt(cvv2, aes_key_client)
                              --> RSA_encrypt(aes_key_client, rsa_public)
                              --> cardData.setToken(RSA_encrypt_result)
```

### 9.3 ObfuscateJWT (Firma de Request)

El request hacia FOH no envia datos en plano. Se usa `ObfuscateJWT` para:
- Tomar el payload (`{otpId, digitosTarjeta, principal}`)
- Firmarlo con la clave privada PKCS#8
- Generar un JWT string que FOH valida con la clave publica correspondiente

### 9.4 SipCardExecutor

Patron proporcionado por `lib-foundation-toh`:
- Wrapping de HTTP client con sesion FOH automatica
- Resolucion de token OAuth2 via `us-gateway-auth-foh`
- Cache de token en Redis (TTL: 250s)
- En este servicio se configura con `ignoreFindToken: true` (usa el token pasado por header)

### 9.5 AOP - @FohResponseValidate

Implementacion propia (no usa la libreria compartida `foh-response-validator`):
- Annotation `@FohResponseValidate` aplicada a nivel de clase en `CardRepositoryImpl`
- Aspect `FohResponseValidateAspect` intercepta con `@AfterReturning`
- `FohResponseValidateHandler.validate()` verifica:
  - `codigo == -1` o `codigo == 999` -> `INTERNAL_SERVER_ERROR`
  - `codigo >= 1` -> `UNPROCESSABLE_ENTITY` con codigo y mensaje custom

### 9.6 CouldEncrypt / CouldDecrypt

Interfaces de `lib-foundation-toh` que definen comportamiento de encriptacion:
- `CardDataEncrypt implements CouldDecrypt`: declara `decryptFields() = ["dataEncode"]`
- `CardData implements CouldEncrypt`: declara `encryptFields() = ["expirationDate", "cvv2", "number"]`

### 9.7 CustomJsonSerializable

Deserializadores estrictos de Jackson que rechazan coercion de tipos:
- `StringDeserializer`: Rechaza numeros y booleanos parseados como String
- `IntegerDeserializer`: Solo acepta `VALUE_NUMBER_INT`

### 9.8 RequestHeaderInterceptor

Interceptor que copia headers de request a MDC (Mapped Diagnostic Context) para logging estructurado. Headers propagados:
- `X-Transactional-Id`, `X-User-Id`, `X-Auth-FOH`, `X-Platform`, `X-App-Version`, etc.

---

## 10. Mapeo a Migracion v3

### Destino v3

| AS-IS | TO-BE v3 | Capa v3 | Scope |
|-------|----------|---------|-------|
| `us-domain-details-toh` | **`bs-sip-toh-card-cvv-data`** | Producto | Features SIP #05, #06 |

### Que significa "absorbido"

En la arquitectura v3, la capa Domain desaparece. La logica de este servicio se integra directamente dentro de `bs-sip-toh-card-cvv-data`, que sera un microservicio de la capa Producto. Esto implica:

1. **Eliminacion de un salto de red:** Actualmente UX -> Domain -> FOH (2 saltos). En v3: ux-card-data -> core services (1 salto).

2. **La logica criptografica se mantiene intacta:** El patron decrypt-reencrypt es critico y debe migrarse sin modificaciones funcionales. Los beans de `EncryptUtilConfig` y `FoundationConfig` se reubican dentro de `bs-sip-toh-card-cvv-data`.

3. **Cambio de libreria:** Se migra de `lib-foundation-toh` v1.2.5 a integracion directa con core services usando los nuevos HTTP clients de v3 (con @EndpointTimeout).

4. **Eliminacion de us-ext-foh como intermediario:** En v3 cada MS integra directamente con los core services necesarios.

### Impacto en la Migracion

| Aspecto | Impacto | Riesgo |
|---------|---------|--------|
| Logica criptografica | Alto - debe preservarse exactamente | Alto |
| Claves RSA/AES | Alto - migracion de secretos | Alto |
| Validacion FOH (AOP) | Medio - reemplazar por `foh-response-validator` | Bajo |
| SipCardExecutor | Medio - reemplazar por nuevo HTTP client | Medio |
| ObfuscateJWT | Alto - firma JWT debe mantenerse | Medio |

### Endpoints v3 Proyectados

```
POST /card-data/v1/details
```

---

## 11. Deuda Tecnica

### DT-01: Credenciales criptograficas como defaults en YAML (CRITICO)

**Descripcion:** El archivo `application.yml` contiene valores default para claves RSA privada/publica, password AES, y clave privada JWT. Aunque se sobreescriben en produccion via variables de entorno, su presencia en el codigo fuente viola PCI-DSS Requirement 3.4 (render PAN unreadable).

**Impacto:** Si el repositorio fuera comprometido, un atacante tendria acceso a claves criptograficas (al menos las de QA/local).

**Remediacion v3:** Usar un secret manager (GCP Secret Manager o Azure Key Vault) sin defaults en YAML.

### DT-02: Falta de spring-boot-starter-actuator

**Descripcion:** El `application.yml` configura endpoints de management (health, info, metrics) pero el `pom.xml` no incluye `spring-boot-starter-actuator`. Los endpoints de health check no estarian funcionales.

**Impacto:** Sin health checks, Kubernetes no puede hacer liveness/readiness probes correctamente.

**Remediacion v3:** Incluir actuator con configuracion apropiada.

### DT-03: Implementacion propia de validacion FOH en lugar de libreria compartida

**Descripcion:** El servicio implementa su propia validacion de respuestas FOH (`FohResponseValidateHandler`, `FohResponseValidateAspect`) en lugar de usar la libreria compartida `foh-response-validator` v3.17.0. Esto duplica logica y puede causar inconsistencias si los codigos de error de FOH cambian.

**Impacto:** Mantenimiento duplicado, posible divergencia de comportamiento con otros servicios.

**Remediacion v3:** Unificar usando `foh-response-validator`.

### DT-04: Sin Circuit Breaker

**Descripcion:** No hay circuit breaker para la llamada a FOH API. Si FOH se degrada, este servicio bloqueara threads (aunque sean virtual threads) indefinidamente hasta el timeout de 10 segundos.

**Impacto:** Cascading failures si FOH responde lento.

**Remediacion v3:** Implementar Resilience4j CircuitBreaker con configuracion por endpoint.

### DT-05: @CrossOrigin(origins = "*")

**Descripcion:** El controller tiene CORS habilitado para todos los origenes. Aunque la seguridad se delega a Apigee, esto podria permitir llamadas directas desde cualquier origen si el servicio fuera accesible sin pasar por el gateway.

**Impacto:** Riesgo de seguridad si se expone directamente.

**Remediacion v3:** Eliminar @CrossOrigin y confiar en la configuracion de Apigee/Ingress.

### DT-06: Sin Spring Security

**Descripcion:** No hay ninguna configuracion de Spring Security. La autenticacion se delega completamente a Apigee y a los headers propagados.

**Impacto:** Cualquier servicio dentro del cluster puede llamar al endpoint sin autenticacion.

**Remediacion v3:** Evaluar mTLS entre servicios o validacion de tokens internos.

### DT-07: Manejo de excepciones custom no estandarizado

**Descripcion:** Usa `ApiExceptionHandler` propio en lugar de la libreria `exception-handler` compartida. El formato de error (`ApiResponseError{code, message}`) difiere del formato estandar UX/SIMPLE del ecosistema.

**Impacto:** Respuestas de error inconsistentes para el consumidor upstream.

**Remediacion v3:** Usar `exception-handler` con `response-type: SIMPLE` para capa domain.

### DT-08: Sin tests visibles en el analisis

**Descripcion:** Aunque JaCoCo esta configurado, no se analizaron los tests existentes. La exclusion de `MainApplication`, `config` y `Constants` del reporte sugiere que la cobertura real podria ser baja.

**Impacto:** Riesgo de regresiones en migracion.

**Remediacion v3:** Asegurar cobertura minima del 80% en logica criptografica.

---

## 12. Referencias

### Documentos Internos

| Documento | Seccion | Descripcion |
|-----------|---------|-------------|
| `technical-guide-as-is.md` | 5.3.1 | Definicion del servicio AS-IS |
| `technical-guide-as-is.md` | 7.1 | Foundation Library (lib-foundation-toh) |
| `technical-guide-as-is.md` | 7.3 | Patrones de encriptacion |
| `technical-guide-as-is.md` | 7.4 | Problematica de timeouts |
| `technical-guide-as-is.md` | 8.1 #7 | Deuda tecnica: credenciales en configs |
| `migration-proposal-v3.md` | - | Propuesta de migracion a ux-card-data |

### Archivos Fuente Clave

| Archivo | Path Relativo | Funcion |
|---------|---------------|---------|
| CardDataController.java | `controller/` | Unico endpoint REST |
| CardDataServiceImpl.java | `service/impl/` | Logica principal: decrypt -> parse -> encrypt |
| CardRepositoryImpl.java | `repository/impl/` | Comunicacion con FOH via SipCardExecutor |
| EncryptUtilConfig.java | `config/foundation/` | Configuracion de beans criptograficos |
| FoundationConfig.java | `config/foundation/` | Beans foundation: HTTP client, JWT, encrypt/decrypt |
| FohResponseValidateHandler.java | `utils/` | Validacion custom de respuestas FOH |

### Servicios Core Relacionados

| Servicio | Rol |
|----------|-----|
| us-core-customer-service | Resolucion de customer ID (via foundation) |
| us-gateway-auth-foh-service | Token OAuth2 para FOH (via foundation, cache Redis 250s) |
| FOH API (apis.tarjetaoh.com.pe) | Source of truth para datos de tarjeta encriptados |

### Algoritmos Criptograficos Usados

| Algoritmo | Uso | Clase |
|-----------|-----|-------|
| RSA/ECB/PKCS1Padding | Encriptacion asimetrica de claves AES | AsymmetricEncryptionUtility |
| AES/CBC/PKCS5Padding | Encriptacion simetrica de datos | SymmetricEncryptionUtility |
| RSA PKCS#8 | Firma JWT | ObfuscateJWT |
| X.509 Certificate | Clave publica RSA | AsymmetricKeyUtility |
