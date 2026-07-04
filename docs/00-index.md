# OrgMRI - indeks dokumentacji

Ten katalog zawiera pełną dokumentację koncepcyjną, produktową i techniczną OrgMRI.

## Szybka ścieżka czytania

### Dla sponsora, fundora lub inwestora

1. [Dokumentacja sponsora i fundora](01-sponsor-brief.md)
2. [Opis produktu i funkcjonalności](02-product-functional-spec.md)
3. [Plan działania i roadmapa](07-roadmap.md)

### Dla CTO / tech leada

1. [Architektura i stack techniczny](03-architecture-and-stack.md)
2. [Integracje API](04-api-integrations.md)
3. [Model danych i analityka grafowa](05-data-model-and-analytics.md)
4. [Struktura repozytorium i modułów](09-repository-structure.md)
5. [Wdrożenie na cluster Kubernetes](08-cluster-deployment.md)

### Dla security / compliance

1. [Bezpieczeństwo, prywatność i compliance](06-security-privacy-compliance.md)
2. [Integracje API](04-api-integrations.md)
3. [Wdrożenie na cluster Kubernetes](08-cluster-deployment.md)

## Dokumenty

| Plik | Cel |
| --- | --- |
| `01-sponsor-brief.md` | Pitch i uzasadnienie biznesowe dla sponsora/fundora |
| `02-product-functional-spec.md` | Funkcje produktu, role, dashboardy, moduły |
| `03-architecture-and-stack.md` | Architektura, komponenty, technologie i odpowiedzialności |
| `04-api-integrations.md` | Integracje Slack, Teams, Jira, GitHub, Google, HRIS, SSO |
| `05-data-model-and-analytics.md` | Graf, model danych, metryki, algorytmy |
| `06-security-privacy-compliance.md` | Prywatność, bezpieczeństwo, retencja, compliance |
| `07-roadmap.md` | Fazy budowy, MVP, pilot, beta, enterprise |
| `08-cluster-deployment.md` | Kubernetes, Helm, sekrety, observability, CI/CD |
| `09-repository-structure.md` | Proponowana struktura kodu i ownership modułów |
| `10-database-design.md` | Projekt baz danych, tabele, Primary Key i Foreign Key |
| `11-postgresql-erd-diagrams.md` | Graficzne diagramy ERD dla tabel PostgreSQL |

## Najważniejsze założenie produktu

OrgMRI nie jest narzędziem do kontroli pracowników. To system do diagnozowania przepustowości organizacji. Mierzy opóźnienia, zależności i zatory w przepływie decyzji, domyślnie bez analizy treści wiadomości.
