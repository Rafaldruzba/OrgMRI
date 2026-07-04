# OrgMRI - struktura repozytorium i modułów

## Proponowany model repo

Na start rekomendowane jest monorepo. Pozwala szybciej rozwijać wspólne typy zdarzeń, kontrakty API, connectory i dashboardy. W późniejszej fazie największe serwisy ingestion/analytics mogą zostać wydzielone.

## Struktura katalogów

```text
orgmri/
  apps/
    web/
    api/
    ingest/
    analytics-api/
    simulation-worker/
    reports-worker/
  packages/
    domain/
    event-schema/
    auth/
    ui/
    config/
    observability/
  connectors/
    slack/
    microsoft-graph/
    jira/
    github/
    google-workspace/
    hris-csv/
  services/
    normalizer/
    graph-builder/
    alerting/
    identity-mapping/
  infra/
    helm/
    terraform/
    docker/
    local-dev/
  docs/
  tests/
    e2e/
    contract/
    fixtures/
```

## Moduły i odpowiedzialności

| Moduł | Język | Odpowiedzialność | Potrzebuje |
| --- | --- | --- | --- |
| `apps/web` | TypeScript/Next.js | UI, dashboardy, symulacje, admin | API, SSO, feature flags |
| `apps/api` | TypeScript/NestJS | REST API, RBAC, tenant context | PostgreSQL, Redis, OIDC |
| `apps/ingest` | Go albo TypeScript | publiczne webhooki, szybkie ACK, walidacja podpisów | Kafka, secrets |
| `apps/analytics-api` | Python/FastAPI | udostępnianie wyników analityki | Neo4j, PostgreSQL |
| `apps/simulation-worker` | Python | reorganizacje, Digital Twin, scenariusze | Neo4j, object storage |
| `apps/reports-worker` | TypeScript/Python | PDF, eksporty, board deck | API, S3/MinIO |
| `packages/domain` | TypeScript | wspólne typy domenowe | używane przez API/UI |
| `packages/event-schema` | TypeScript/JSON Schema | kontrakt `OrgEvent` | schema registry |
| `packages/auth` | TypeScript | RBAC, tenant guards, policies | OIDC/SAML |
| `packages/ui` | TypeScript/React | komponenty UI | design tokens |
| `packages/observability` | TypeScript/Python | logging, tracing, metryki | OpenTelemetry |
| `connectors/slack` | TypeScript | OAuth, Events API, mapowanie Slack | Slack App |
| `connectors/microsoft-graph` | TypeScript | Graph subscriptions, Teams/Mail/Calendar | Entra ID App |
| `connectors/jira` | TypeScript | Jira REST/Webhooks | Atlassian OAuth |
| `connectors/github` | TypeScript | GitHub App/Webhooks/API | GitHub App |
| `connectors/google-workspace` | TypeScript | Gmail/Calendar Pub/Sub | Google Cloud Project |
| `services/normalizer` | TypeScript | raw event -> `OrgEvent` | Kafka, PostgreSQL |
| `services/graph-builder` | Python/Go | `OrgEvent` -> graf | Kafka, Neo4j |
| `services/alerting` | TypeScript | alerty i powiadomienia | Kafka, Slack/Teams/email |
| `services/identity-mapping` | TypeScript | mapowanie kont z narzędzi na osoby | HRIS, PostgreSQL |

## Kontrakty wewnętrzne

### `OrgEvent`

Wspólny format zdarzeń między connectorami, normalizerem, graph-builderem i analityką.

### `PersonIdentity`

Model łączący wiele kont jednej osoby:

```json
{
  "org_person_id": "person_123",
  "tenant_id": "org_456",
  "identities": [
    { "source": "slack", "source_user_id": "U123" },
    { "source": "github", "source_user_id": "octocat" },
    { "source": "jira", "source_user_id": "abc-123" }
  ]
}
```

### `DecisionInsight`

Model insightu prezentowanego w dashboardzie:

```json
{
  "insight_id": "ins_123",
  "tenant_id": "org_456",
  "type": "bottleneck",
  "severity": "high",
  "confidence": 0.82,
  "title": "38% projektów zatrzymuje się u 4 osób",
  "affected_projects": ["proj_1", "proj_2"],
  "recommended_actions": [
    "Rozdzielić approval security na dwóch reviewerów",
    "Ustawić SLA decyzji dla blokujących ticketów"
  ]
}
```

## Standardy techniczne

- OpenAPI dla publicznego API.
- JSON Schema lub Protobuf dla zdarzeń.
- Contract tests dla connectorów.
- Idempotencja każdego webhooka.
- Feature flags dla modułów beta.
- OpenTelemetry we wszystkich serwisach.
- Brak logowania treści wiadomości.

## Lokalne uruchomienie docelowe

Docelowo development powinien działać przez:

```bash
docker compose up
pnpm install
pnpm dev
```

Minimalny local stack:

- PostgreSQL,
- Redis,
- Redpanda,
- Neo4j,
- API,
- Web App,
- mock connector events.

## Ownership

| Obszar | Owner |
| --- | --- |
| Integracje | Integration Engineering |
| API i multi-tenancy | Backend Platform |
| Graf i analityka | Data/Graph Engineering |
| Dashboardy | Product Engineering |
| Cluster i CI/CD | Platform/DevOps |
| Security/compliance | Security Lead |

