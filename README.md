# OrgMRI

OrgMRI to system klasy Organizational Intelligence, który pokazuje, gdzie firma traci energię decyzyjną. Produkt nie mierzy "kto pracuje najwięcej". Mierzy, gdzie praca czeka na decyzję, akceptację, wiedzę, zależność lub formalny przekaz.

OrgMRI działa jak rezonans organizacji: buduje graf przepływu decyzji między ludźmi, zespołami, projektami i narzędziami, a następnie wykrywa zatory, ukryte punkty awarii i rzeczywistą strukturę wpływu.

## Problem

W firmach 100-2000 osób zarząd zwykle widzi objawy:

- projekty się opóźniają,
- ludzie są zajęci,
- spotkań jest więcej,
- KPI spadają,
- roadmapy przesuwają się bez jednej oczywistej przyczyny.

OrgMRI odpowiada na pytanie, którego nie pokazuje Jira, Slack ani klasyczny BI:

**Dlaczego organizacja zwalnia i gdzie dokładnie powstaje opóźnienie decyzyjne?**

## Główne funkcje

- **Decision Flow MRI** - graf przepływu decyzji i zależności między osobami, projektami i zespołami.
- **Decision Latency Analytics** - pomiar czasu pracy vs czasu oczekiwania na decyzję.
- **Decision Bottleneck Detector** - wykrywanie osób, zespołów i rytuałów, na których zatrzymują się projekty.
- **Reorganization Simulator** - symulacja wpływu reorganizacji, awansów, odejść i zmian struktury na czas decyzyjny.
- **Bus Factor Detector** - identyfikacja pojedynczych punktów awarii, ukrytej wiedzy i osób nieformalnie krytycznych.
- **Shadow Organization Map** - mapa rzeczywistej struktury wpływu, niezależna od schematu organizacyjnego.
- **Organizational Digital Twin** - cyfrowy bliźniak firmy do symulowania wzrostu, kryzysów, przejęć i zmian operacyjnych.

## Zasada prywatności

OrgMRI domyślnie nie analizuje treści wiadomości ani kodu. Analizuje metadane przepływu:

- kto zainicjował zdarzenie,
- kto był adresatem lub właścicielem następnego kroku,
- kiedy zdarzenie nastąpiło,
- jakiego projektu, ticketu, pull requesta, spotkania lub procesu dotyczyło,
- jak długo element czekał między krokami.

Treść może być przetwarzana wyłącznie w trybie opt-in, po anonimizacji i z politykami retencji ustalonymi przez klienta.

## Proponowany stack

- Frontend: TypeScript, Next.js, React, TanStack Query, Cytoscape.js/D3.js.
- API produktowe: TypeScript, NestJS, OpenAPI.
- Connectory i webhooki: TypeScript/NestJS oraz Go dla wysokiego wolumenu zdarzeń.
- Event streaming: Kafka albo Redpanda.
- Workflow: Temporal.
- Dane relacyjne: PostgreSQL + TimescaleDB.
- Graf organizacyjny: Neo4j Enterprise albo Amazon Neptune.
- Analytics/ML: Python, FastAPI, NetworkX, Neo4j GDS, PyTorch Geometric.
- Cache i kolejki pomocnicze: Redis.
- Obiekty i archiwum: S3/MinIO.
- Deployment: Kubernetes, Helm, Terraform, Argo CD, Prometheus, Grafana, Loki, Vault/External Secrets.

## Dokumentacja

- [Indeks dokumentacji](docs/00-index.md)
- [Dokumentacja sponsora i fundora](docs/01-sponsor-brief.md)
- [Opis produktu i funkcjonalności](docs/02-product-functional-spec.md)
- [Architektura i stack techniczny](docs/03-architecture-and-stack.md)
- [Integracje API](docs/04-api-integrations.md)
- [Model danych i analityka grafowa](docs/05-data-model-and-analytics.md)
- [Bezpieczeństwo, prywatność i compliance](docs/06-security-privacy-compliance.md)
- [Plan działania i roadmapa](docs/07-roadmap.md)
- [Wdrożenie na cluster Kubernetes](docs/08-cluster-deployment.md)
- [Struktura repozytorium i modułów](docs/09-repository-structure.md)
- [Projekt bazy danych](docs/10-database-design.md)
- [Diagramy ERD PostgreSQL](docs/11-postgresql-erd-diagrams.md)

## Status projektu

To repozytorium zawiera dokumentację koncepcyjną i techniczną dla MVP oraz docelowej platformy OrgMRI. Następny etap to przygotowanie proof of concept z trzema integracjami: Jira, Slack i GitHub.
