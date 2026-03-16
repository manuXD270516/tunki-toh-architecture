# Tunki TOH — Arquitectura de Migracion v3.4

> Documentacion arquitectonica para la migracion del ecosistema **Tunki TOH** (Tarjeta de Credito SIP / Tarjeta OH).

## Contexto

| Aspecto | Detalle |
|---------|---------|
| **AS-IS** | 18 microservicios en Java 21 + Spring Boot 3.5.x (4 capas tecnicas, CQRS fisico) |
| **TO-BE** | 15 microservicios en Java 25 + Spring Boot 4.0 + MongoDB 7.x (3 capas por scope de negocio) |
| **Naming** | `{tipo}-sip-toh-{micro}` — prefijos: `jn` (Journey), `pd` (Producto), `bs` (Negocio) |
| **Endpoints** | ~70 endpoints con convencion `/{tipo}-sip-toh-{micro}/v1/{resource}` |
| **Timeline** | ~38 semanas en 4 fases |

## Documentacion

### Documentos Vigentes (v3.4)

| # | Documento | Descripcion | Lineas |
|---|-----------|-------------|--------|
| 1 | [`migration-proposal-v3.md`](docs/migration-proposal-v3.md) | Propuesta principal: 15 MS, ~70 endpoints, timeline, stack | 1,652 |
| 2 | [`implementation-guide.md`](docs/implementation-guide.md) | Patrones de codigo, scaffolding, @EndpointTimeout, CB, Cache, Outbox | 1,111 |
| 3 | [`mongodb-schemas.md`](docs/mongodb-schemas.md) | 14 databases, ~27 collections, ~35 indices, Change Streams | 901 |
| 4 | [`c4-model-v3.md`](docs/c4-model-v3.md) | 5 niveles C4: System Context, Container, Component, Code, Deployment | 624 |
| 5 | [`risk-matrix-v3.md`](docs/risk-matrix-v3.md) | 16 riesgos con scoring, heatmap, plan de monitoreo | 601 |
| 6 | [`presentation-guide-lt.md`](docs/presentation-guide-lt.md) | Presentacion para Leadership Team (AS-IS + TO-BE + Roadmap) | 1,193 |
| 7 | [`technical-guide-as-is.md`](docs/technical-guide-as-is.md) | Analisis detallado de los 18 repos existentes | 2,251+ |
| 8 | [`as-is-repos/README.md`](docs/as-is-repos/README.md) | Indice de 18 docs per-repo (version antigua) | 235 |

### Documentos de Referencia (Historicos)

| Documento | Descripcion |
|-----------|-------------|
| [`migration-proposal-v2.md`](docs/migration-proposal-v2.md) | Propuesta v2 (19→7 MS) — referencia para schemas MongoDB, Outbox |
| [`migration-proposal-toh.md`](docs/migration-proposal-toh.md) | Propuesta v1 (19→4 MS) — historico |
| [`migration-high-level.md`](docs/migration-high-level.md) | Vision ejecutiva v1 con justificacion tecnica |

## Estructura del Repositorio

```
tunki-toh-architecture/
├── README.md                          ← Este archivo
├── docs/
│   ├── migration-proposal-v3.md       ← Propuesta vigente v3.4
│   ├── implementation-guide.md        ← Patrones de codigo
│   ├── mongodb-schemas.md             ← Schemas MongoDB
│   ├── c4-model-v3.md                 ← Modelo C4
│   ├── risk-matrix-v3.md              ← Matriz de riesgos
│   ├── presentation-guide-lt.md       ← Guia de presentacion LT
│   ├── technical-guide-as-is.md       ← Guia tecnica AS-IS
│   ├── migration-high-level.md        ← Vision ejecutiva (historico)
│   ├── migration-proposal-v2.md       ← Propuesta v2 (referencia)
│   ├── migration-proposal-toh.md      ← Propuesta v1 (historico)
│   ├── convention-ux-bs-pr.md         ← Referencia de convencion UX-BS-PR
│   ├── as-is-repos/                   ← 18 docs per-repo (version antigua AS-IS)
│   │   ├── README.md                  ← Indice de repos AS-IS
│   │   ├── ux/                        ← 8 repos capa UX (BFF)
│   │   ├── gateway/                   ← 6 repos capa Gateway
│   │   ├── domain/                    ← 3 repos capa Domain
│   │   └── external/                  ← 1 repo (ext-foh)
│   └── assets/
│       └── sip-flows/                 ← Diagramas de flujo SIP (PNG)
└── .gitignore
```

## Arquitectura TO-BE (v3.4)

```
┌─────────────────────────────────────────────────────────┐
│                    APIGEE (API Gateway)                  │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│  🟡 JOURNEY (1 MS)                                      │
│  jn-sip-toh-dispatcher (WebFlux)                        │
└──────────────┬───────────────────────────┬──────────────┘
               │                           │
┌──────────────▼──────────────┐ ┌─────────▼──────────────┐
│  🟠 PRODUCTO (8 MS)         │ │  🔵 NEGOCIO (6 MS)     │
│  pd-sip-toh-home            │ │  bs-sip-toh-payments    │
│  pd-sip-toh-eecc            │ │  bs-sip-toh-product-req │
│  pd-sip-toh-campaigns       │ │  bs-sip-toh-activation  │
│  pd-sip-toh-installments    │ │  bs-sip-toh-card-ch-pin │
│  pd-sip-toh-cash-credit     │ │  bs-sip-toh-card-config │
│  pd-sip-toh-cash-advance    │ │  bs-sip-toh-card-cvv    │
│  pd-sip-toh-defer           │ └─────────────────────────┘
│  pd-sip-toh-credit-line     │
└─────────────────────────────┘
```

## Stack Tecnologico

| Componente | Tecnologia |
|------------|------------|
| Runtime | Java 25 LTS + Spring Boot 4.0 |
| Dispatcher | Spring WebFlux (solo `jn-sip-toh-dispatcher`) |
| Database | MongoDB 7.x (Replica Set, 14 databases) |
| Cache | Redis Cluster 7.x + Caffeine L1 |
| Messaging | GCP Pub/Sub (Outbox pattern) |
| Resilience | Resilience4j 2.x (CB + Retry + TimeLimiter) |

---

> **Tunki TOH v3.4** — Novacomp / SomosOH / Financiera OH
