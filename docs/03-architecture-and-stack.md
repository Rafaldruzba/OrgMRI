# OrgMRI - architektura i stack techniczny

## Założenia architektoniczne

OrgMRI jest platformą event-driven. System zbiera zdarzenia z narzędzi pracy, normalizuje je do wspólnego modelu, zapisuje w logu zdarzeń, buduje graf organizacyjny i uruchamia analitykę opóźnień decyzyjnych.

Zasady:

- privacy-first: analiza metadanych zamiast treści,
- multi-tenant by design,
- event sourcing dla audytowalności,
- graf jako główna reprezentacja organizacji,
- obliczenia batch i near-real-time,
- możliwość wdrożenia SaaS, private cloud lub on-prem.

## Architektura logiczna

```mermaid
flowchart TD
    A[Slack / Teams / Jira / GitHub / Calendar / Mail] --> B[Connector Layer]
    B --> C[Webhook Receiver + OAuth Manager]
    C --> D[Event Normalizer]
    D --> E[Kafka / Redpanda]
    E --> F[Event Store PostgreSQL]
    E --> G[Graph Builder]
    G --> H[Neo4j / Neptune]
    H --> I[Analytics Engine Python]
    I --> J[Insights API]
    J --> K[Web App]
    I --> L[Simulation Engine]
    L --> J
    J --> M[Reports / Alerts]
```

## Komponenty systemu

| Komponent | Odpowiedzialność | Technologia | Potrzebuje |
| --- | --- | --- | --- |
| Web App | Dashboardy, grafy, symulacje, admin | TypeScript, Next.js, React | API, SSO, CDN |
| API Gateway | API produktowe, RBAC, tenant context | TypeScript, NestJS | PostgreSQL, Redis, OpenAPI |
| Connector Layer | Integracje z narzędziami pracy | TypeScript/NestJS, Go | OAuth, webhooks, kolejki |
| Webhook Receiver | Odbiór zdarzeń zewnętrznych | Go lub NestJS | public ingress, podpisy webhooków |
| OAuth Manager | Autoryzacja i odświeżanie tokenów | TypeScript | Vault/KMS, PostgreSQL |
| Event Normalizer | Mapowanie zdarzeń na model OrgMRI | TypeScript | schema registry, Kafka |
| Event Stream | Trwały strumień zdarzeń | Kafka/Redpanda | storage, monitoring |
| Event Store | Historia zdarzeń i audyt | PostgreSQL + TimescaleDB | backup, szyfrowanie |
| Graph Builder | Budowa grafu osób, decyzji i zależności | Python/Go | Kafka, Neo4j |
| Graph Database | Relacje organizacyjne | Neo4j Enterprise / Neptune | persistent volumes |
| Analytics Engine | Metryki, bottlenecks, bus factor | Python, FastAPI, NetworkX, Neo4j GDS | graf, event store |
| Simulation Engine | Digital Twin i reorganizacje | Python, Ray/Temporal | graf, modele scenariuszy |
| Report Service | PDF, board deck, eksporty | TypeScript/Python | object storage |
| Alert Service | Alerty email/Slack/Teams | TypeScript | event stream, integracje |
| Admin Console | Integracje, polityki, audyt | Next.js/NestJS | RBAC, SSO |

## Stack aplikacyjny

### Frontend

- TypeScript,
- Next.js,
- React,
- TanStack Query,
- Cytoscape.js dla grafów interaktywnych,
- D3.js dla wykresów i niestandardowych wizualizacji,
- Tailwind CSS albo design system enterprise,
- Playwright dla testów end-to-end.

### Backend produktowy

- TypeScript,
- NestJS,
- REST/OpenAPI jako publiczny kontrakt,
- GraphQL tylko dla wewnętrznych ekranów grafowych, jeśli potrzebne,
- PostgreSQL jako baza aplikacyjna,
- Redis jako cache i rate limit,
- OpenTelemetry dla tracingu.

### Connectory

- TypeScript/NestJS dla connectorów OAuth i administracji,
- Go dla receiverów webhooków o wysokiej przepustowości,
- wspólny format zdarzeń `OrgEvent`,
- idempotencja po `source_event_id`,
- retry i dead-letter queue.

### Analityka

- Python,
- FastAPI dla serwisów analitycznych,
- NetworkX dla prototypowania,
- Neo4j Graph Data Science dla produkcyjnych metryk grafowych,
- PyTorch Geometric dla późniejszych modeli predykcyjnych,
- Pandas/Polars dla batch analytics.

### Workflow

- Temporal do długich procesów:
  - synchronizacja historii,
  - odświeżanie tokenów,
  - batch recompute grafu,
  - generowanie raportów,
  - symulacje.

### Dane

- PostgreSQL: tenant, użytkownicy, konfiguracja, integracje, event store.
- TimescaleDB: metryki czasowe i serie decision latency.
- Neo4j/Neptune: graf organizacyjny.
- S3/MinIO: raporty, eksporty, snapshoty symulacji.
- Redis: cache, sesje, rate limit, krótkotrwałe locki.

## Format zdarzenia wewnętrznego

```json
{
  "event_id": "evt_01HX...",
  "tenant_id": "org_123",
  "source": "jira",
  "source_event_id": "jira-issue-updated-10001-1710000000",
  "occurred_at": "2026-06-17T10:20:00Z",
  "ingested_at": "2026-06-17T10:20:03Z",
  "actor": {
    "source_user_id": "abc",
    "org_person_id": "person_1"
  },
  "target": {
    "type": "issue",
    "source_id": "PROJ-123"
  },
  "action": "status_changed",
  "context": {
    "project_id": "proj_1",
    "team_id": "team_1",
    "from": "In Review",
    "to": "Blocked"
  },
  "content_policy": {
    "contains_content": false,
    "redacted": true
  }
}
```

## Model usług

### `orgmri-api`

Odpowiada za:

- autoryzację użytkowników,
- RBAC,
- dashboard API,
- konfigurację tenantów,
- integracje,
- eksporty.

### `orgmri-ingest`

Odpowiada za:

- odbiór webhooków,
- walidację podpisów,
- idempotencję,
- publikację do streamu.

### `orgmri-normalizer`

Odpowiada za:

- mapowanie danych źródłowych na `OrgEvent`,
- anonimizację,
- wzbogacanie o tenant/person/project mapping.

### `orgmri-graph-builder`

Odpowiada za:

- tworzenie węzłów i krawędzi,
- aktualizację grafu,
- snapshoty grafu per dzień/tydzień.

### `orgmri-analytics`

Odpowiada za:

- decision latency,
- bottlenecks,
- centrality,
- bus factor,
- shadow organization,
- scoring zdrowia przepływu.

### `orgmri-simulation`

Odpowiada za:

- symulacje reorganizacji,
- scenariusze Digital Twin,
- porównanie baseline vs scenario,
- zapisywanie wyników.

### `orgmri-reports`

Odpowiada za:

- PDF dla zarządu,
- eksport CSV/JSON,
- snapshoty dashboardów,
- board deck.

## Środowiska

- `local` - Docker Compose dla developmentu.
- `dev` - wspólny cluster developerski.
- `staging` - dane syntetyczne i testowe integracje.
- `prod` - produkcja multi-tenant.
- `private-cloud` - dedykowane wdrożenie klienta.

