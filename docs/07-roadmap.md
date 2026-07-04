# OrgMRI - plan działania i roadmapa

## Faza 0: Discovery i design partner

Czas: 2-4 tygodnie.

Cele:

- wybrać 2-3 firmy design partners,
- potwierdzić najważniejsze use case'y,
- ustalić minimalny zakres danych,
- przygotować politykę prywatności pilota,
- zdefiniować metryki sukcesu.

Rezultaty:

- specyfikacja MVP,
- mapa integracji,
- backlog,
- architektura docelowa,
- plan pilota.

## Faza 1: MVP techniczne

Czas: 8-12 tygodni.

Zakres:

- integracja Jira,
- integracja Slack,
- integracja GitHub,
- pipeline ingestion,
- normalizacja `OrgEvent`,
- PostgreSQL event store,
- Neo4j graph store,
- podstawowy dashboard,
- decision latency dla ticketów i PR-ów,
- bottleneck detector v1.

Kryteria ukończenia:

- stabilny odbiór webhooków,
- idempotencja zdarzeń,
- mapa osób i projektów,
- dashboard top bottlenecks,
- raport pilota po 30 dniach.

## Faza 2: Pilot sponsorowany

Czas: 30-45 dni.

Zakres:

- wdrożenie u design partnera,
- onboarding integracji,
- zbiór danych,
- tygodniowe raporty,
- finalny executive report.

Kryteria sukcesu:

- wykrycie mierzalnych zatorów,
- rekomendacje zaakceptowane przez sponsora,
- decyzja o rozszerzeniu pilota,
- feedback do roadmapy.

## Faza 3: Produkt beta

Czas: 3-4 miesiące.

Zakres:

- Microsoft Graph,
- Google Workspace,
- HRIS CSV/SFTP,
- Shadow Organization Map,
- Bus Factor Detector,
- alerty,
- SSO,
- RBAC,
- eksport PDF.

Kryteria ukończenia:

- 5-10 klientów beta,
- stabilność integracji,
- dashboard executive,
- gotowe materiały security review.

## Faza 4: Enterprise

Czas: 6-9 miesięcy.

Zakres:

- Reorganization Simulator,
- Organizational Digital Twin v1,
- SCIM,
- audit logs,
- private cloud deployment,
- data residency,
- SOC 2 readiness.

Kryteria ukończenia:

- pierwsze wdrożenia enterprise,
- symulacje używane w decyzjach zarządu,
- pakiet compliance,
- proces sprzedaży enterprise.

## Backlog funkcjonalny

### Must have MVP

- Jira connector,
- Slack connector,
- GitHub connector,
- identity mapping,
- event normalizer,
- graph builder,
- decision latency,
- bottleneck dashboard,
- tenant admin,
- basic RBAC.

### Should have beta

- Microsoft Graph,
- Google Workspace,
- bus factor,
- shadow org,
- alerty,
- raport PDF,
- SSO,
- HRIS import.

### Could have enterprise

- Digital Twin,
- symulator reorganizacji,
- custom metrics,
- API dla BI,
- private cloud,
- fine-grained privacy controls,
- model predykcyjny odejść ryzyk procesowych bez analizy prywatnej.

## Zespół potrzebny do MVP

- 1 product lead,
- 1 backend/integration engineer,
- 1 data/graph engineer,
- 1 frontend engineer,
- 1 security/privacy advisor part-time,
- 1 design partner/customer success part-time.

## Zespół potrzebny do wersji enterprise

- 2 backend engineers,
- 2 integration engineers,
- 2 data/ML engineers,
- 2 frontend engineers,
- 1 DevOps/platform engineer,
- 1 product designer,
- 1 security/compliance lead,
- 1 customer success/implementation lead.

## Kamienie milowe

| Milestone | Termin | Wynik |
| --- | --- | --- |
| M0 | tydzień 2 | podpisany design partner |
| M1 | tydzień 6 | działający ingestion Jira/Slack/GitHub |
| M2 | tydzień 10 | pierwszy graf organizacyjny |
| M3 | tydzień 12 | dashboard decision latency |
| M4 | tydzień 16 | raport pilota |
| M5 | miesiąc 6 | beta z bus factor i shadow org |
| M6 | miesiąc 9-12 | simulator i private cloud |

