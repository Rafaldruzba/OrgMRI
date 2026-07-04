# OrgMRI - wdrożenie na cluster Kubernetes

## Cel

Dokument opisuje docelowe wdrożenie OrgMRI na Kubernetes. Ten wariant nadaje się dla SaaS, private cloud i środowisk enterprise.

## Wymagania cluster

Minimalne środowisko dla pilota:

- Kubernetes 1.29+,
- 3 nody aplikacyjne,
- 2 vCPU / 8 GB RAM per node minimum,
- managed PostgreSQL lub operator PostgreSQL,
- managed Kafka/Redpanda lub operator,
- managed Neo4j/Neptune albo Neo4j w clusterze,
- ingress controller,
- cert-manager,
- external-secrets,
- monitoring.

Środowisko produkcyjne:

- osobne node pools dla ingestion, analytics i frontend/API,
- autoscaling,
- backup i disaster recovery,
- private networking,
- WAF,
- centralne logowanie,
- sekrety w Vault/KMS,
- data residency per region.

## Namespace

```text
orgmri-system
orgmri-prod
orgmri-staging
orgmri-observability
```

## Komponenty Kubernetes

| Komponent | Typ | Skalowanie |
| --- | --- | --- |
| `web-app` | Deployment | HPA CPU/RPS |
| `api` | Deployment | HPA CPU/RPS |
| `ingest` | Deployment | HPA po lag Kafka |
| `normalizer` | Deployment | HPA po lag Kafka |
| `graph-builder` | Deployment/CronJob | harmonogram + event driven |
| `analytics` | Deployment | CPU/memory |
| `simulation` | Job/Worker | kolejka scenariuszy |
| `reports` | Worker | kolejka raportów |
| `temporal` | Stateful/managed | produkcyjnie managed preferowane |
| `redis` | Stateful/managed | managed preferowane |

## Helm charts

Proponowana struktura:

```text
deploy/
  helm/
    orgmri/
      Chart.yaml
      values.yaml
      templates/
        api.yaml
        web-app.yaml
        ingest.yaml
        normalizer.yaml
        analytics.yaml
        ingress.yaml
        serviceaccount.yaml
        externalsecret.yaml
  terraform/
    aws/
    azure/
    gcp/
```

## Zmienne środowiskowe

### API

```text
NODE_ENV=production
DATABASE_URL=postgres://...
REDIS_URL=redis://...
KAFKA_BROKERS=redpanda:9092
OIDC_ISSUER_URL=https://...
OIDC_CLIENT_ID=...
VAULT_ADDR=https://...
PUBLIC_APP_URL=https://app.orgmri.com
```

### Ingestion

```text
KAFKA_BROKERS=redpanda:9092
WEBHOOK_PUBLIC_URL=https://api.orgmri.com/v1/webhooks
SLACK_SIGNING_SECRET_REF=...
GITHUB_WEBHOOK_SECRET_REF=...
JIRA_WEBHOOK_SECRET_REF=...
MSGRAPH_CLIENT_SECRET_REF=...
```

### Analytics

```text
POSTGRES_DSN=postgres://...
NEO4J_URI=bolt://neo4j:7687
NEO4J_USER=...
NEO4J_PASSWORD_REF=...
MODEL_REGISTRY_URL=s3://orgmri-models
```

## Sekrety

Sekrety nie powinny być trzymane w plain Kubernetes Secret zarządzanym ręcznie. Rekomendacja:

- External Secrets Operator,
- AWS Secrets Manager / Azure Key Vault / GCP Secret Manager,
- HashiCorp Vault dla private cloud,
- rotacja tokenów OAuth.

## Ingress

Wymagane endpointy publiczne:

```text
https://app.example.com
https://api.example.com
https://api.example.com/v1/webhooks/slack
https://api.example.com/v1/webhooks/github
https://api.example.com/v1/webhooks/jira
https://api.example.com/v1/webhooks/microsoft-graph
https://api.example.com/v1/webhooks/google-pubsub
```

Webhook receiver musi odpowiadać szybko. Ciężkie przetwarzanie trafia do kolejki.

## Bazy danych

### PostgreSQL

Zalecenia:

- managed database,
- point-in-time recovery,
- szyfrowanie,
- read replica dla analytics,
- migracje przez Flyway/Prisma/Knex w jobie deploy.

### Neo4j

Zalecenia:

- produkcyjnie Neo4j Enterprise albo Aura,
- backup snapshotów,
- ograniczone połączenia z namespace aplikacji,
- osobny user read-only dla analytics read.

### Kafka/Redpanda

Zalecenia:

- topic retention minimum 7-30 dni dla raw events,
- dead-letter topics per connector,
- consumer lag alerts,
- schema registry.

## Observability

### Metryki

- Prometheus,
- Grafana,
- Kafka consumer lag,
- webhook success rate,
- API latency,
- graph build duration,
- simulation duration,
- connector error rate.

### Logi

- Loki albo ELK,
- logi strukturalne JSON,
- bez payloadów z treścią wiadomości,
- redakcja tokenów.

### Tracing

- OpenTelemetry,
- trace id od webhooka do insightu,
- sampling per tenant.

## CI/CD

Proponowany pipeline:

1. lint,
2. test unit,
3. test integration,
4. build Docker images,
5. scan images,
6. publish images,
7. deploy staging przez Argo CD,
8. smoke tests,
9. manual approval,
10. deploy production.

## Strategia deploymentu

- blue/green dla API i web app,
- rolling update dla workerów,
- pause/resume consumerów przy migracjach,
- migracje backward-compatible,
- feature flags.

## Backup i disaster recovery

Backup:

- PostgreSQL PITR,
- Neo4j snapshots,
- object storage versioning,
- eksport konfiguracji tenantów,
- backup sekretów zgodnie z polityką KMS/Vault.

RPO/RTO dla enterprise:

- RPO: 15 minut dla PostgreSQL,
- RTO: 4 godziny dla pilota,
- RTO: 1 godzina dla enterprise.

## Checklist wdrożenia

1. Utworzyć cluster i namespace.
2. Skonfigurować ingress i TLS.
3. Podłączyć secrets manager.
4. Wdrożyć PostgreSQL, Kafka/Redpanda, Redis, Neo4j.
5. Uruchomić migracje.
6. Wdrożyć API i web app.
7. Wdrożyć ingestion i normalizer.
8. Skonfigurować OAuth apps dla integracji.
9. Dodać webhook URLs w systemach źródłowych.
10. Uruchomić smoke tests.
11. Sprawdzić metryki i logi.
12. Włączyć pierwszego tenanta.

