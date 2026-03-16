# Matriz de Riesgos — Migracion v3.4 (18 → 15 MS)
## Tunki TOH — Tarjeta de Credito SIP

**Fecha:** 2026-03-12 | **Version:** 1.1
**Referencia:** [`migration-proposal-v3.md`](migration-proposal-v3.md) (v3.4)

---

## Indice

1. [Metodologia](#1-metodologia)
2. [Heatmap de Riesgos](#2-heatmap-de-riesgos)
3. [Catalogo de Riesgos](#3-catalogo-de-riesgos)
4. [Resumen Consolidado](#4-resumen-consolidado)
5. [Plan de Monitoreo](#5-plan-de-monitoreo)
6. [Riesgos Aceptados](#6-riesgos-aceptados-consciously-accepted)

---

## 1. METODOLOGIA

### 1.1 Escala de Impacto

| Nivel | Valor | Definicion |
|-------|-------|-----------|
| **Critico** | 5 | Indisponibilidad total o perdida de datos financieros |
| **Alto** | 4 | Degradacion severa de servicio o inconsistencia transaccional |
| **Medio** | 3 | Funcionalidad parcial afectada, workaround disponible |
| **Bajo** | 2 | Inconveniente menor, sin impacto al usuario final |
| **Minimo** | 1 | Cosmético o interno, sin impacto operativo |

### 1.2 Escala de Probabilidad

| Nivel | Valor | Definicion |
|-------|-------|-----------|
| **Muy alta** | 5 | >80% de ocurrencia sin mitigacion |
| **Alta** | 4 | 60-80% de ocurrencia |
| **Media** | 3 | 30-60% de ocurrencia |
| **Baja** | 2 | 10-30% de ocurrencia |
| **Muy baja** | 1 | <10% de ocurrencia |

### 1.3 Risk Score

```
Risk Score = Impacto x Probabilidad
```

| Score | Nivel | Accion |
|-------|-------|--------|
| **15-25** | 🔴 Critico | Mitigacion obligatoria antes de iniciar |
| **8-14** | 🟠 Alto | Plan de mitigacion definido con responsable |
| **4-7** | 🟡 Medio | Monitorear y mitigar durante ejecucion |
| **1-3** | 🟢 Bajo | Aceptar riesgo, monitorear |

---

## 2. HEATMAP DE RIESGOS

```mermaid
quadrantChart
    title Matriz de Riesgos v3.4
    x-axis Baja Probabilidad --> Alta Probabilidad
    y-axis Bajo Impacto --> Alto Impacto
    quadrant-1 Mitigar urgente
    quadrant-2 Monitorear de cerca
    quadrant-3 Aceptar
    quadrant-4 Mitigar proactivamente
    R01 Core Downtime: [0.35, 0.95]
    R02 Data Loss: [0.15, 0.95]
    R03 15MS Overhead: [0.65, 0.58]
    R04 Timeline Slip: [0.75, 0.65]
    R05 Campaigns SPOF: [0.35, 0.55]
    R06 WebFlux Curve: [0.60, 0.40]
    R07 Change Streams: [0.30, 0.75]
    R08 MySQL Migration: [0.50, 0.80]
    R09 Naming Adoption: [0.45, 0.20]
    R10 Scope Creep: [0.70, 0.50]
    R11 Team Bandwidth: [0.65, 0.60]
    R12 Apigee Routing: [0.40, 0.50]
    R13 PCI Compliance: [0.25, 0.85]
    R14 Rollback Complexity: [0.45, 0.60]
    R15 Product-Requests Overhead: [0.50, 0.60]
    R16 OTP Centralization SPOF: [0.40, 0.65]
```

---

## 3. CATALOGO DE RIESGOS

### 3.1 Riesgos Arquitectonicos (v3.4)

---

#### R01 — Indisponibilidad de Core Services durante migracion

| Atributo | Valor |
|----------|-------|
| **Categoria** | Infraestructura |
| **Impacto** | 5 (Critico) |
| **Probabilidad** | 2 (Baja) |
| **Risk Score** | 🟠 **10** |
| **Fase afectada** | Phase 1-3 (Shadow + Cutover) |

**Descripcion:**
Los 15 MS dependen de 8 core services (`us-core-customer`, `us-core-account`, `us-core-operation`, `us-core-user`, `us-core-worker`, `us-core-commerce`, `us-component-notification`, `us-component-cache`). Si un core service cae durante el cutover, multiples MS quedan sin servicio simultaneamente. A diferencia del AS-IS donde el gateway absorbe fallas, en v3.4 cada MS es un cliente directo.

**Mitigacion:**
- Circuit breaker (Resilience4j) obligatorio en **cada** core service client con fallback degradado
- Retry con backoff exponencial (max 3 reintentos, jitter 100-500ms)
- Health check `/actuator/health` que incluya estado de core services dependientes
- Shadow mode: correr MS nuevo y legacy en paralelo 2 semanas antes de cutover
- Runbook de rollback: revertir DNS/Apigee route en <5 min

**Responsable:** Tech Lead + SRE
**KPI de mitigacion:** Circuit breaker open rate < 1% en produccion

---

#### R02 — Perdida o inconsistencia de datos en migracion MySQL → MongoDB

| Atributo | Valor |
|----------|-------|
| **Categoria** | Datos |
| **Impacto** | 5 (Critico) |
| **Probabilidad** | 2 (Baja) |
| **Risk Score** | 🟠 **10** |
| **Fase afectada** | Phase 0 (Foundation) |

**Descripcion:**
La migracion de cache y datos operacionales de MySQL a MongoDB 7.x (14 databases) requiere conversion de schemas relacionales a documentos. Riesgo de datos huerfanos, tipos incompatibles, o perdida durante la transferencia batch. Los datos PCI-DSS en `sip_card_cvv` requieren encriptacion at-rest en MongoDB.

**Mitigacion:**
- Dual-write temporal: escribir en MySQL y MongoDB durante 2 semanas (reconciliacion diaria)
- Script de validacion post-migracion: count, checksum, sampling aleatorio (5% de registros)
- MongoDB Atlas encryption at-rest habilitado con KMIP para bases PCI (sip_card_cvv)
- Backup point-in-time (oplog) configurado antes de cada batch de migracion
- NO migrar datos historicos — solo datos operacionales activos (cache, logs recientes)

**Responsable:** DBA + Tech Lead
**KPI de mitigacion:** 0 discrepancias en reconciliacion diaria durante dual-write

---

#### R03 — Overhead operacional de 15 microservicios

| Atributo | Valor |
|----------|-------|
| **Categoria** | Operaciones |
| **Impacto** | 3 (Medio) |
| **Probabilidad** | 4 (Alta) |
| **Risk Score** | 🟠 **12** |
| **Fase afectada** | Post-migracion (operacion continua) |

**Descripcion:**
Pasar de 18 repos monoliticos (con capas compartidas) a 15 MS independientes multiplica la carga operacional: 15 pipelines CI/CD, 15 MongoDB databases, 15 health checks, 15 sets de alertas, 15 configs de Kubernetes. El equipo actual puede no tener ancho de banda para operar 15 MS simultaneamente.

**Mitigacion:**
- **Maven archetype** unico con health, metrics, logging, error handling pre-configurados
- **Shared libraries**: `sip-encrypt-util`, `sip-exception-handler`, `sip-core-client` (nuevo)
- Helm chart parametrizado (1 template, 15 values files)
- Dashboards Grafana pre-armados por tipo de MS (pd/bs) — solo 3 prefijos simplifican
- AlertManager con reglas por capa (product: latency > p95, business: error rate > 0.1%)
- GitOps con ArgoCD para deploy unificado

**Responsable:** DevOps + Tech Lead
**KPI de mitigacion:** Tiempo promedio de deploy de un MS < 10 min

---

#### R04 — Desbordamiento del timeline de 36 semanas

| Atributo | Valor |
|----------|-------|
| **Categoria** | Proyecto |
| **Impacto** | 3 (Medio) |
| **Probabilidad** | 4 (Alta) |
| **Risk Score** | 🟠 **12** |
| **Fase afectada** | Todas las fases |

**Descripcion:**
38 semanas (~9.5 meses) para migrar 18 repos a 15 MS es optimista. Factores: dependencia de equipos externos (core services, Apigee, infra), descubrimiento de complejidad oculta en repos legacy, requerimientos nuevos del negocio que compiten por recursos, integracion OTP centralizado en product-requests.

**Mitigacion:**
- Buffer de 2 semanas entre cada fase (ya incluido en el Gantt como Shadow + Cutover)
- Priorizar MS por valor de negocio: `bs-sip-toh-payments` y `pd-sip-toh-home` primero
- Feature freeze en repos legacy durante la fase de migracion activa de ese MS
- Reunion semanal de blockers con stakeholders de core services
- Plan de entrega incremental: cada fase entrega valor independiente (no es todo-o-nada)

**Responsable:** Project Manager + Tech Lead
**KPI de mitigacion:** Desviacion por fase < 1 semana

---

#### R05 — `pd-sip-toh-campaigns` como componente critico de navegacion

| Atributo | Valor |
|----------|-------|
| **Categoria** | Arquitectura |
| **Impacto** | 3 (Medio) — reducido en v3.4 |
| **Probabilidad** | 2 (Baja) — reducido en v3.4 |
| **Risk Score** | 🟡 **6** |
| **Fase afectada** | Phase 1 (Producto) + operacion continua |

**Descripcion:**
En v3.4, `pd-sip-toh-campaigns` solo maneja lectura (listar, navegar, elegibilidad general). La ejecucion de sub-productos se delega a `bs-sip-toh-product-requests`. Si campaigns cae, la navegacion a sub-productos se degrada pero la ejecucion de solicitudes en curso no se afecta.

**Mitigacion:**
- **Multi-replica** obligatorio: min 3 pods en produccion (HPA: 3-10 pods)
- Cache agresivo en Redis (campanas cambian max 1 vez/dia): TTL 1h con refresh async
- **Fallback graceful**: si campaigns cae, la app muestra home sin banners (degradacion, no error)
- Circuit breaker en la app movil: si campaigns retorna 5xx 3 veces consecutivas, dejar de llamar por 5min
- Separacion READ/WRITE (v3.4) reduce el impacto significativamente

**Responsable:** Tech Lead + Mobile Lead
**KPI de mitigacion:** Uptime de pd-sip-toh-campaigns > 99.95%

---

#### R06 — Curva de aprendizaje de Spring WebFlux para dispatcher

| Atributo | Valor |
|----------|-------|
| **Categoria** | Personas |
| **Impacto** | 2 (Bajo) |
| **Probabilidad** | 4 (Alta) |
| **Risk Score** | 🟡 **8** |
| **Fase afectada** | Phase 1 (Journey) |

**Descripcion:**
`jn-sip-toh-dispatcher` es el unico MS con WebFlux (non-blocking/reactive). El equipo esta familiarizado con MVC. WebFlux tiene un modelo de programacion diferente (Mono/Flux, schedulers, backpressure) que puede generar bugs sutiles (thread starvation, memory leaks en streams no terminados).

**Mitigacion:**
- Capacitacion de 1 semana en WebFlux antes de iniciar Phase 1
- El dispatcher es **simple** por diseno: solo routing, sin logica de negocio — minimiza superficie de error
- Code review obligatorio por senior con experiencia en reactive
- Pair programming para las primeras 2 semanas del dispatcher
- Si el equipo no se siente comodo, alternativa: Spring Cloud Gateway (ya es WebFlux pero con configuracion declarativa, sin codigo custom)

**Responsable:** Tech Lead
**KPI de mitigacion:** 0 bugs de reactive en produccion durante primera semana

---

#### R07 — Fiabilidad de MongoDB Change Streams para Outbox

| Atributo | Valor |
|----------|-------|
| **Categoria** | Infraestructura |
| **Impacto** | 4 (Alto) |
| **Probabilidad** | 2 (Baja) |
| **Risk Score** | 🟠 **8** |
| **Fase afectada** | Phase 2-3 (Negocio + Sub-Productos) |

**Descripcion:**
El Outbox Pattern se basa en MongoDB Change Streams para detectar nuevos documentos en la coleccion `outbox_events` y publicar a GCP Pub/Sub (~50ms). Los Change Streams dependen del oplog — si el oplog se llena o la conexion se interrumpe, se pueden perder eventos. Afecta MS transaccionales: payments, cash-credit, cash-advance.

**Mitigacion:**
- **Resume token** persistido en MongoDB: al reconectar, retoma desde el ultimo evento procesado
- Oplog size de 48h (vs default 1h) para tolerar interrupciones largas
- **Sweeper job** cada 5 minutos: busca outbox_events con status=PENDING y age > 2min → re-publica
- Dead letter queue en Pub/Sub para eventos que fallan 3x
- Alerta si outbox_events PENDING > 100 en los ultimos 5 minutos
- Reconciliacion diaria: comparar conteo outbox vs conteo Pub/Sub

**Responsable:** DBA + Backend Lead
**KPI de mitigacion:** Perdida de eventos = 0; Latencia p99 de outbox < 500ms

---

#### R08 — Complejidad de migracion de datos MySQL → MongoDB

| Atributo | Valor |
|----------|-------|
| **Categoria** | Datos |
| **Impacto** | 4 (Alto) |
| **Probabilidad** | 3 (Media) |
| **Risk Score** | 🟠 **12** |
| **Fase afectada** | Phase 0 (Foundation) |

**Descripcion:**
Aunque v3.3 minimiza migracion de datos (cada MS parte "limpio" con MongoDB), algunos datos operacionales deben migrarse: caches calientes, configuraciones de tarjeta, logs de auditoria recientes. Ademas, el schema mapping de MySQL (normalizado, relacional) a MongoDB (denormalizado, documentos) requiere decisiones de diseno por cada coleccion.

**Mitigacion:**
- Documento de MongoDB schemas con mapping explicito por coleccion (ver `mongodb-schemas.md`)
- Fase de migracion separada (no en paralelo con build de MS)
- Solo migrar datos activos de los ultimos 90 dias — datos historicos quedan en MySQL (read-only)
- Validacion automatica post-migracion: scripts que comparan conteo + sampling por tabla
- Rollback: MySQL sigue activo (read-only) durante 30 dias post-migracion

**Responsable:** DBA + Backend Lead
**KPI de mitigacion:** 100% de datos validados antes de cutover

---

### 3.2 Riesgos Organizacionales

---

#### R09 — Adopcion inconsistente de la naming convention

| Atributo | Valor |
|----------|-------|
| **Categoria** | Procesos |
| **Impacto** | 2 (Bajo) |
| **Probabilidad** | 3 (Media) |
| **Risk Score** | 🟡 **6** |
| **Fase afectada** | Todas las fases |

**Descripcion:**
La naming convention `{tipo}-sip-toh-{micro}` con solo 3 prefijos (jn/pd/bs) debe aplicarse consistentemente en: nombre del repo, nombre del artefacto Maven, base de datos MongoDB, paths de Apigee, documentacion, dashboards, alertas. En v3.4, la simplificacion a 3 prefijos (eliminando `product`) reduce la complejidad.

**Mitigacion:**
- Checklist de naming por MS (repo, artifact, db, apigee path, k8s namespace, dashboard)
- Validacion en CI: `groupId` y `artifactId` del `pom.xml` deben seguir el patron
- Script de verificacion que escanea los 15 repos buscando inconsistencias
- Documentacion centralizada con la tabla de mapping v3.3 → v3.4
- Solo 3 prefijos (jn/pd/bs) simplifica la adopcion vs 4 prefijos en v3.3

**Responsable:** Tech Lead
**KPI de mitigacion:** 0 inconsistencias en auditoria mensual

---

#### R10 — Scope creep: features nuevos durante migracion

| Atributo | Valor |
|----------|-------|
| **Categoria** | Proyecto |
| **Impacto** | 3 (Medio) |
| **Probabilidad** | 4 (Alta) |
| **Risk Score** | 🟠 **12** |
| **Fase afectada** | Todas las fases |

**Descripcion:**
Durante los 9 meses de migracion, el negocio seguira solicitando nuevas features. Si se implementan en los repos legacy, se duplica el esfuerzo (implementar en legacy + re-migrar). Si se implementan en los repos nuevos, se compite por resources con la migracion.

**Mitigacion:**
- **Feature freeze** en repos legacy una vez que el MS equivalente esta en desarrollo
- Nuevos requerimientos se priorizan contra el backlog de migracion (no automaticamente se agregan)
- Features urgentes (hotfixes) se implementan en legacy y se documentan para re-migration
- Cadencia bisemanal de priorizacion con Product Owner y LT
- Sprint capacity: 70% migracion / 30% mantenimiento+hotfixes durante fases activas

**Responsable:** Project Manager + Product Owner
**KPI de mitigacion:** Feature freeze respetado > 90% del tiempo

---

#### R11 — Ancho de banda del equipo para 15 MS

| Atributo | Valor |
|----------|-------|
| **Categoria** | Personas |
| **Impacto** | 3 (Medio) |
| **Probabilidad** | 4 (Alta) |
| **Risk Score** | 🟠 **12** |
| **Fase afectada** | Phase 2-3 |

**Descripcion:**
Phase 2 (Negocio) construye 6 MS en 10 semanas. Si el equipo tiene 4-5 desarrolladores, eso es >1 MS por persona, con shadow testing y cutover simultaneos. Burnout y calidad reducida son riesgos reales.

**Mitigacion:**
- MS con menos endpoints primero: `bs-sip-toh-card-change-pin` (2 ep), `bs-sip-toh-card-config` (3 ep), `bs-sip-toh-activation` (4 ep) pueden hacerse en paralelo rapido
- **Maven archetype** reduce boilerplate a <2h de setup por MS
- Pair programming para MS criticos (payments, card-cvv-data)
- Phase 2 stagger: no todos los 6 MS inician el mismo dia — escalonar por complejidad
- Considerar contratacion temporal de 1-2 devs senior para la phase 2

**Responsable:** Engineering Manager
**KPI de mitigacion:** Velocity sostenida (sin caida >20% entre sprints)

---

#### R12 — Configuracion de Apigee para routing a 15 MS

| Atributo | Valor |
|----------|-------|
| **Categoria** | Infraestructura |
| **Impacto** | 3 (Medio) |
| **Probabilidad** | 3 (Media) |
| **Risk Score** | 🟡 **9** |
| **Fase afectada** | Phase 1-3 (cada cutover) |

**Descripcion:**
Apigee debe reconfigurar rutas para cada MS nuevo durante el cutover. Con `jn-sip-toh-dispatcher`, hay una decision arquitectonica: Apigee enruta directo a cada MS, o Apigee → dispatcher → MS? La coordinacion con el equipo de Apigee puede ser un blocker si tienen su propio backlog.

**Mitigacion:**
- Decidir temprano (Phase 0): Apigee directo vs via dispatcher — ADR documentado
- Pre-configurar rutas de Apigee en modo "inactive" durante la construccion (activar en cutover)
- Reunion de alineacion con equipo de Apigee antes de cada fase
- Endpoint convention uniforme facilita configuracion batch: `/{ms-name}/**`
- Si Apigee es bottleneck: considerar dispatcher como unico target, simplificando Apigee a 1 sola ruta

**Responsable:** Tech Lead + Apigee Team Lead
**KPI de mitigacion:** Configuracion de Apigee completada 1 semana antes del cutover

---

### 3.3 Riesgos de Compliance y Seguridad

---

#### R13 — Cumplimiento PCI-DSS en nueva arquitectura

| Atributo | Valor |
|----------|-------|
| **Categoria** | Compliance |
| **Impacto** | 5 (Critico) |
| **Probabilidad** | 2 (Baja) |
| **Risk Score** | 🟠 **10** |
| **Fase afectada** | Phase 2 (bs-sip-toh-card-cvv-data, bs-sip-toh-card-change-pin) |

**Descripcion:**
`bs-sip-toh-card-cvv-data` y `bs-sip-toh-card-change-pin` manejan datos PCI-DSS (numero de tarjeta, CVV, PIN). La nueva arquitectura con MongoDB y Redis debe cumplir los mismos controles PCI del sistema actual. Si no se valida antes de produccion, el ecosistema puede perder la certificacion PCI.

**Mitigacion:**
- Encryption at-rest: MongoDB Atlas con KMIP, o community con Vault + LUKS
- Encryption in-transit: TLS 1.3 obligatorio para MongoDB, Redis, y entre MS
- Datos PCI NUNCA en Redis cache (ya definido: `bs-sip-toh-card-cvv-data` no usa cache)
- Audit trail completo en MongoDB (`card_data_access_log` con TTL 365d)
- Revision de seguridad pre-produccion con equipo de InfoSec antes del cutover de Phase 2
- Datos PCI en MongoDB separado (database `sip_card_cvv` con controles adicionales de acceso)

**Responsable:** InfoSec Lead + Tech Lead
**KPI de mitigacion:** Aprobacion de InfoSec antes de cutover Phase 2

---

#### R14 — Complejidad de rollback durante cutover

| Atributo | Valor |
|----------|-------|
| **Categoria** | Operaciones |
| **Impacto** | 4 (Alto) |
| **Probabilidad** | 3 (Media) |
| **Risk Score** | 🟠 **12** |
| **Fase afectada** | Phase 1-3 (cada cutover) |

**Descripcion:**
Si un MS nuevo falla post-cutover, se necesita revertir al sistema legacy. Pero si ya se escribieron datos en MongoDB (y no en MySQL), el rollback puede causar inconsistencia. Especialmente critico para MS transaccionales (payments, cash-credit).

**Mitigacion:**
- **Dual-write** durante las primeras 48h post-cutover: MS nuevo escribe en MongoDB + legacy escribe en MySQL
- Apigee traffic split: 10% → 50% → 100% (canary deployment) con metricas de error rate
- Rollback plan por MS documentado en runbook: max 15 min para revertir routing
- Para MS read-only (home, eecc, campaigns): rollback simple — solo revertir ruta en Apigee
- Para MS write (payments, cash-credit): mantener MySQL activo (read-only) durante 30 dias como safety net
- Automatizar rollback con script: `./rollback.sh <ms-name>` que revierte Apigee + DNS

**Responsable:** SRE + Tech Lead
**KPI de mitigacion:** Rollback ejecutado en < 15 min en simulacion pre-produccion

---

### 3.4 Riesgos v3.4-especificos (NUEVOS)

#### R15 — Overhead de orquestacion en `bs-sip-toh-product-requests`

| Atributo | Valor |
|----------|-------|
| **Categoria** | Arquitectura |
| **Impacto** | 3 (Medio) |
| **Probabilidad** | 3 (Media) |
| **Risk Score** | 🟡 **9** |
| **Fase afectada** | Phase 2 (Negocio) + Phase 3 (Sub-Productos) |

**Descripcion:**
`bs-sip-toh-product-requests` introduce un hop adicional en el flujo de ejecucion de sub-productos: App → product-requests (OTP) → pd-sip-toh-{sub-product} (ejecucion). Este overhead de orquestacion agrega latencia (~2-3s por el flujo OTP) y complejidad de manejo de errores (que pasa si el OTP se valida pero la delegacion falla?).

**Mitigacion:**
- Timeout Tier 4 (15s) para el endpoint `/requests/execute` — suficiente para OTP + delegacion
- **Idempotency key obligatorio** en product-requests asegura que retries no dupliquen ejecuciones
- **Distributed lock** por usuario + sub-producto previene requests concurrentes
- Circuit breaker en la llamada interna a pd-sip-toh-{sub-product}
- Simulaciones y validaciones van DIRECTO al sub-producto (sin product-requests) — solo ejecucion pasa por el orquestador
- Monitoreo de latencia p95 del flujo completo (initiate → OTP → execute)

**Responsable:** Tech Lead
**KPI de mitigacion:** Latencia p95 del flujo execute < 12s

---

#### R16 — Centralizacion de OTP como SPOF potencial

| Atributo | Valor |
|----------|-------|
| **Categoria** | Arquitectura |
| **Impacto** | 4 (Alto) |
| **Probabilidad** | 2 (Baja) |
| **Risk Score** | 🟡 **8** |
| **Fase afectada** | Phase 2+ (operacion continua) |

**Descripcion:**
Centralizar OTP en `bs-sip-toh-product-requests` significa que si este MS cae, NINGUNA solicitud de sub-producto (cash-credit, cash-advance, defer, credit-line) puede ejecutarse. En v3.3, el OTP estaba embebido en cada MS (distribuido), lo que evitaba un SPOF. En v3.4, la centralizacion simplifica la logica pero concentra el riesgo.

**Mitigacion:**
- **Multi-replica** obligatorio: min 2 pods, HPA hasta 6 pods por carga
- Health check con dependency check a `us-core-user` (OTP provider)
- **Circuit breaker** en la llamada a us-core-user: si OTP provider cae, retornar error claro (no degradar silenciosamente)
- Las operaciones READ (simulaciones, validaciones, campanas) NO dependen de product-requests — siguen funcionando
- Retry con backoff en la app: si product-requests retorna 503, retry en 2s, 4s, 8s
- Alerting: si error rate > 5% en 5 min, escalar automaticamente

**Responsable:** Tech Lead + SRE
**KPI de mitigacion:** Uptime de bs-sip-toh-product-requests > 99.9%

---

## 4. RESUMEN CONSOLIDADO

### 4.1 Tabla Resumen por Score

| # | Riesgo | I | P | Score | Nivel |
|---|--------|---|---|-------|-------|
| R03 | 15 MS overhead operacional | 3 | 4 | **12** | 🟠 Alto |
| R04 | Timeline slip (38 semanas) | 3 | 4 | **12** | 🟠 Alto |
| R08 | Migracion MySQL → MongoDB | 4 | 3 | **12** | 🟠 Alto |
| R10 | Scope creep durante migracion | 3 | 4 | **12** | 🟠 Alto |
| R11 | Team bandwidth para 15 MS | 3 | 4 | **12** | 🟠 Alto |
| R14 | Rollback complexity | 4 | 3 | **12** | 🟠 Alto |
| R01 | Core services downtime | 5 | 2 | **10** | 🟠 Alto |
| R02 | Data loss en migracion | 5 | 2 | **10** | 🟠 Alto |
| R13 | PCI-DSS compliance | 5 | 2 | **10** | 🟠 Alto |
| R12 | Apigee routing config | 3 | 3 | **9** | 🟡 Medio |
| R15 | Product-requests orchestration overhead | 3 | 3 | **9** | 🟡 Medio |
| R06 | WebFlux learning curve | 2 | 4 | **8** | 🟡 Medio |
| R07 | Change Streams reliability | 4 | 2 | **8** | 🟡 Medio |
| R16 | OTP centralization SPOF | 4 | 2 | **8** | 🟡 Medio |
| R05 | Campaigns componente critico | 3 | 2 | **6** | 🟡 Medio |
| R09 | Naming convention adoption | 2 | 3 | **6** | 🟡 Medio |

### 4.2 Distribucion por Categoria

| Categoria | Cantidad | Riesgos |
|-----------|----------|---------|
| Infraestructura | 3 | R01, R07, R12 |
| Datos | 2 | R02, R08 |
| Arquitectura | 3 | R05, R15, R16 |
| Operaciones | 2 | R03, R14 |
| Proyecto | 2 | R04, R10 |
| Personas | 2 | R06, R11 |
| Compliance | 1 | R13 |
| Procesos | 1 | R09 |

### 4.3 Top 5 Riesgos que Requieren Atencion Inmediata

```mermaid
graph LR
    subgraph "Top 5 — Mitigar antes de Phase 1"
        R03["R03: 15 MS Overhead<br/>Score: 12<br/><i>Maven archetype + GitOps</i>"]
        R08["R08: MySQL → MongoDB<br/>Score: 12<br/><i>Dual-write + validacion</i>"]
        R10["R10: Scope Creep<br/>Score: 12<br/><i>Feature freeze + cadencia</i>"]
        R14["R14: Rollback<br/>Score: 12<br/><i>Canary + dual-write</i>"]
        R11["R11: Team Bandwidth<br/>Score: 12<br/><i>Phased rollout + automation</i>"]
    end

    style R03 fill:#ff922b,stroke:#e8590c,color:#fff
    style R08 fill:#ff922b,stroke:#e8590c,color:#fff
    style R10 fill:#ff922b,stroke:#e8590c,color:#fff
    style R14 fill:#ff922b,stroke:#e8590c,color:#fff
    style R11 fill:#ff922b,stroke:#e8590c,color:#fff
```

---

## 5. PLAN DE MONITOREO

### 5.1 Cadencia de Revision

| Frecuencia | Actividad | Participantes |
|-----------|-----------|--------------|
| **Semanal** | Review de blockers activos (R04, R10, R11) | Tech Lead + PM |
| **Bisemanal** | Review de riesgos tecnicos (R01-R08, R12-R16) | Tech Lead + SRE + DBA |
| **Mensual** | Review completo de la matriz (16 riesgos) | LT + Tech Lead + PM |
| **Por fase** | Revision pre-cutover (R01, R02, R13, R14, R15, R16) | Full team |

### 5.2 Triggers de Escalacion

| Condicion | Accion |
|-----------|--------|
| Risk score sube a 15+ | Escalacion inmediata a LT |
| 2+ riesgos 🟠 se materializan simultaneamente | Reunion de crisis, evaluar pausa de fase |
| Timeline desviacion > 3 semanas | Re-planificacion de fases restantes |
| Incidente PCI-DSS detectado | Stop inmediato + InfoSec review |
| Core service downtime > 4h durante cutover | Ejecutar rollback automatico |

---

## 6. RIESGOS ACEPTADOS (Consciously Accepted)

| Riesgo | Razon de aceptacion |
|--------|---------------------|
| **14 databases MongoDB** | Aislamiento es mas valioso que el overhead. Mitigation: tooling unificado |
| **WebFlux solo en dispatcher** | Riesgo contenido a 1 MS con logica minima. Alternativa (Spring Cloud Gateway) disponible |
| **Naming convention larga** | `{tipo}-sip-toh-{micro}` es verbose pero auto-documentante. Alineado con convencion empresarial |
| **No migrar datos historicos** | MySQL se mantiene read-only para consultas historicas. Reduce riesgo de migracion |

---

> **Suite de Arquitectura Tunki TOH v3.4** — Ver [`as-is-repos/README.md`](as-is-repos/README.md) para el indice completo de documentacion.
