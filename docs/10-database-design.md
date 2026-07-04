# OrgMRI - projekt bazy danych

## Cel dokumentu

Ten dokument opisuje, jak powinna działać warstwa danych OrgMRI: jakie bazy są potrzebne, za co odpowiada każda z nich, jakie tabele powinny istnieć w bazie relacyjnej oraz gdzie występują Primary Key i Foreign Key.

Graficzne diagramy ERD dla tabel PostgreSQL są w pliku [11-postgresql-erd-diagrams.md](11-postgresql-erd-diagrams.md).

OrgMRI nie powinien trzymać wszystkiego w jednej bazie. Produkt analizuje zdarzenia, graf organizacji, metryki czasowe i raporty, dlatego najlepsza architektura danych składa się z kilku wyspecjalizowanych warstw:

- **PostgreSQL** - dane aplikacyjne, tenant, użytkownicy, integracje, event store, konfiguracja i insighty.
- **TimescaleDB** - metryki czasowe, decision latency, health score, historia pipeline.
- **Neo4j albo Amazon Neptune** - graf organizacyjny, przepływy decyzji, zależności i shadow organization.
- **Redis** - cache, sesje, rate limiting, locki i krótkie dane techniczne.
- **S3/MinIO** - raporty, eksporty, snapshoty grafu i wyniki symulacji.
- **Kafka/Redpanda** - trwały strumień zdarzeń między connectorami, normalizerem, grafem i analityką.

## Główna zasada

PostgreSQL jest źródłem prawdy dla danych aplikacyjnych. Neo4j jest źródłem prawdy dla relacji grafowych. TimescaleDB jest źródłem prawdy dla metryk historycznych. Kafka jest logiem transportowym, a nie finalną bazą biznesową.

## Wspólne reguły modelowania

- Każda tabela z danymi klienta ma `tenant_id`.
- Primary Key powinien być UUID albo ULID, a nie ID z systemu zewnętrznego.
- ID z Jira, Slacka, GitHuba i Microsoft Graph trafiają do pól `source_*`.
- Każde zdarzenie zewnętrzne ma klucz idempotencji: `tenant_id + source + source_event_id`.
- Tokeny OAuth nie są przechowywane jawnie w bazie, tylko jako `secret_ref` do Vault/KMS.
- Treść wiadomości nie jest zapisywana domyślnie.
- Relacje polimorficzne, np. `entity_type + entity_id`, nie mają klasycznego Foreign Key i są walidowane w aplikacji.

## Przepływ danych

```mermaid
flowchart TD
    A[Slack / Teams / Jira / GitHub] --> B[Webhook Receiver]
    B --> C[events.raw_events PostgreSQL]
    B --> D[Kafka raw topics]
    D --> E[Normalizer]
    E --> F[events.normalized_events PostgreSQL]
    E --> G[Kafka normalized events]
    G --> H[Graph Builder]
    H --> I[Neo4j Graph]
    I --> J[Analytics Engine]
    J --> K[TimescaleDB Metrics]
    J --> L[insights PostgreSQL]
    L --> M[Dashboard API]
```

## PostgreSQL - baza aplikacyjna

PostgreSQL przechowuje dane transakcyjne, konfiguracje, mapowania, event store i wynikowe insighty. Zalecany podział na schematy:

| Schemat | Odpowiedzialność |
| --- | --- |
| `app` | tenant, użytkownicy, role, ustawienia aplikacji |
| `identity` | osoby, zespoły, mapowanie kont zewnętrznych |
| `integrations` | integracje, OAuth, webhook endpoints |
| `work` | projekty, work items, statusy i przejścia |
| `events` | raw events i normalized events |
| `insights` | decyzje, bottlenecks, bus factor, rekomendacje |
| `simulation` | scenariusze i wyniki symulacji |
| `graph` | snapshoty grafu |
| `files` | indeks obiektów w S3/MinIO |
| `audit` | audyt działań |

## PostgreSQL ERD

```mermaid
erDiagram
    tenants ||--o{ users : has
    tenants ||--o{ teams : has
    tenants ||--o{ people : has
    tenants ||--o{ connections : has
    tenants ||--o{ projects : has
    tenants ||--o{ raw_events : has
    tenants ||--o{ normalized_events : has

    users ||--o{ user_roles : has
    roles ||--o{ user_roles : grants

    teams ||--o{ teams : parent
    teams ||--o{ people : contains
    people ||--o{ external_identities : maps
    people ||--o{ people : manages

    connections ||--o{ oauth_tokens : uses
    connections ||--o{ webhook_endpoints : exposes
    connections ||--o{ raw_events : receives

    projects ||--o{ work_items : contains
    people ||--o{ work_items : assigned
    work_items ||--o{ work_item_transitions : changes
    raw_events ||--o{ normalized_events : normalizes
    normalized_events ||--o{ work_item_transitions : causes
    work_items ||--o{ decision_points : contains
    people ||--o{ decision_points : participates
```

## `app.tenants`

Przechowuje klientów OrgMRI.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `tenant_id` | UUID/ULID | PK | ID klienta |
| `name` | varchar |  | Nazwa firmy |
| `slug` | varchar | UNIQUE | Unikalny slug w URL |
| `plan` | varchar |  | pilot, growth, enterprise |
| `region` | varchar |  | EU, US, private |
| `status` | varchar |  | active, suspended, deleted |
| `created_at` | timestamptz |  | Data utworzenia |
| `updated_at` | timestamptz |  | Data aktualizacji |

Relacje:

- Primary Key: `tenant_id`.
- Foreign Key: brak.
- Referencjonowana przez tabele tenantowe.

## `app.users`

Użytkownicy aplikacji OrgMRI, czyli osoby logujące się do dashboardu.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `user_id` | UUID/ULID | PK | ID użytkownika |
| `tenant_id` | UUID/ULID | FK | Klient |
| `email` | varchar |  | Email logowania |
| `display_name` | varchar |  | Nazwa widoczna |
| `status` | varchar |  | invited, active, disabled |
| `last_login_at` | timestamptz |  | Ostatnie logowanie |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `user_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Unique: `(tenant_id, email)`.

## `app.roles`

Role aplikacyjne.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `role_id` | UUID/ULID | PK | ID roli |
| `tenant_id` | UUID/ULID | FK | Klient |
| `name` | varchar |  | Admin, Executive, Analyst, Viewer |
| `permissions` | jsonb |  | Lista uprawnień |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `role_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Unique: `(tenant_id, name)`.

## `app.user_roles`

Tabela łącznikowa między użytkownikami i rolami.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `user_id` | UUID/ULID | PK, FK | Użytkownik |
| `role_id` | UUID/ULID | PK, FK | Rola |
| `tenant_id` | UUID/ULID | FK | Klient |
| `assigned_at` | timestamptz |  | Data nadania roli |

Relacje:

- Composite Primary Key: `(user_id, role_id)`.
- Foreign Key: `user_id` -> `app.users.user_id`.
- Foreign Key: `role_id` -> `app.roles.role_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.

## `identity.teams`

Oficjalna struktura zespołów i działów.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `team_id` | UUID/ULID | PK | ID zespołu |
| `tenant_id` | UUID/ULID | FK | Klient |
| `parent_team_id` | UUID/ULID | FK | Zespół nadrzędny |
| `name` | varchar |  | Nazwa zespołu |
| `type` | varchar |  | department, squad, tribe, function |
| `created_at` | timestamptz |  | Data utworzenia |
| `updated_at` | timestamptz |  | Data aktualizacji |

Relacje:

- Primary Key: `team_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `parent_team_id` -> `identity.teams.team_id`.

## `identity.people`

Osoby w organizacji klienta. To nie musi być to samo co `app.users`, bo większość pracowników może nie logować się do OrgMRI.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `person_id` | UUID/ULID | PK | ID osoby |
| `tenant_id` | UUID/ULID | FK | Klient |
| `team_id` | UUID/ULID | FK | Aktualny zespół |
| `manager_person_id` | UUID/ULID | FK | Oficjalny manager |
| `employee_external_id` | varchar |  | ID z HRIS |
| `email` | varchar |  | Email firmowy |
| `display_name` | varchar |  | Nazwa widoczna |
| `status` | varchar |  | active, inactive, contractor |
| `created_at` | timestamptz |  | Data utworzenia |
| `updated_at` | timestamptz |  | Data aktualizacji |

Relacje:

- Primary Key: `person_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `team_id` -> `identity.teams.team_id`.
- Foreign Key: `manager_person_id` -> `identity.people.person_id`.
- Unique: `(tenant_id, email)`.

## `identity.external_identities`

Mapuje konta zewnętrzne na jedną osobę w OrgMRI.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `external_identity_id` | UUID/ULID | PK | ID mapowania |
| `tenant_id` | UUID/ULID | FK | Klient |
| `person_id` | UUID/ULID | FK | Osoba |
| `source` | varchar |  | slack, jira, github, msgraph, google |
| `source_user_id` | varchar |  | ID użytkownika w źródle |
| `source_email` | varchar |  | Email ze źródła |
| `confidence` | numeric |  | Pewność dopasowania |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `external_identity_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `person_id` -> `identity.people.person_id`.
- Unique: `(tenant_id, source, source_user_id)`.

## `integrations.connections`

Skonfigurowane połączenia z systemami zewnętrznymi.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `connection_id` | UUID/ULID | PK | ID integracji |
| `tenant_id` | UUID/ULID | FK | Klient |
| `provider` | varchar |  | slack, jira, github, msgraph, google |
| `display_name` | varchar |  | Nazwa w panelu admina |
| `status` | varchar |  | active, error, disabled |
| `scopes` | jsonb |  | Nadane uprawnienia |
| `settings` | jsonb |  | Ustawienia bez sekretów |
| `created_by_user_id` | UUID/ULID | FK | Użytkownik, który dodał integrację |
| `created_at` | timestamptz |  | Data utworzenia |
| `updated_at` | timestamptz |  | Data aktualizacji |

Relacje:

- Primary Key: `connection_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `created_by_user_id` -> `app.users.user_id`.

## `integrations.oauth_tokens`

Metadane tokenów OAuth. Sekret powinien być w Vault/KMS.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `token_id` | UUID/ULID | PK | ID tokenu |
| `connection_id` | UUID/ULID | FK | Integracja |
| `tenant_id` | UUID/ULID | FK | Klient |
| `secret_ref` | varchar |  | Referencja do sekretu |
| `token_type` | varchar |  | bot, app, user, refresh |
| `expires_at` | timestamptz |  | Data wygaśnięcia |
| `last_rotated_at` | timestamptz |  | Ostatnia rotacja |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `token_id`.
- Foreign Key: `connection_id` -> `integrations.connections.connection_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.

## `integrations.webhook_endpoints`

Webhooki skonfigurowane u dostawców.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `webhook_endpoint_id` | UUID/ULID | PK | ID endpointu |
| `connection_id` | UUID/ULID | FK | Integracja |
| `tenant_id` | UUID/ULID | FK | Klient |
| `provider` | varchar |  | slack, github, jira itd. |
| `external_webhook_id` | varchar |  | ID webhooka u dostawcy |
| `url_path` | varchar |  | Ścieżka endpointu w OrgMRI |
| `secret_ref` | varchar |  | Sekret podpisu webhooka |
| `status` | varchar |  | active, disabled |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `webhook_endpoint_id`.
- Foreign Key: `connection_id` -> `integrations.connections.connection_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.

## `work.projects`

Projekty, inicjatywy, epiki lub strumienie pracy.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `project_id` | UUID/ULID | PK | ID projektu |
| `tenant_id` | UUID/ULID | FK | Klient |
| `source` | varchar |  | jira, github, manual |
| `source_project_id` | varchar |  | ID projektu w źródle |
| `name` | varchar |  | Nazwa projektu |
| `owner_team_id` | UUID/ULID | FK | Zespół właściciel |
| `status` | varchar |  | active, paused, done |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `project_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `owner_team_id` -> `identity.teams.team_id`.
- Unique: `(tenant_id, source, source_project_id)`.

## `work.work_items`

Tickety, issue, pull requesty i inne elementy pracy.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `work_item_id` | UUID/ULID | PK | ID elementu pracy |
| `tenant_id` | UUID/ULID | FK | Klient |
| `project_id` | UUID/ULID | FK | Projekt |
| `source` | varchar |  | jira, github, manual |
| `source_item_id` | varchar |  | ID w systemie źródłowym |
| `type` | varchar |  | issue, pr, task, epic |
| `title_hash` | varchar |  | Hash tytułu, gdy nie zapisujemy treści |
| `status` | varchar |  | Status znormalizowany |
| `assignee_person_id` | UUID/ULID | FK | Aktualny właściciel |
| `created_at_source` | timestamptz |  | Utworzenie w źródle |
| `closed_at_source` | timestamptz |  | Zamknięcie w źródle |
| `updated_at` | timestamptz |  | Aktualizacja w OrgMRI |

Relacje:

- Primary Key: `work_item_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `project_id` -> `work.projects.project_id`.
- Foreign Key: `assignee_person_id` -> `identity.people.person_id`.
- Unique: `(tenant_id, source, source_item_id)`.

## `work.work_item_transitions`

Historia zmian statusu, właściciela i etapów pracy.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `transition_id` | UUID/ULID | PK | ID przejścia |
| `tenant_id` | UUID/ULID | FK | Klient |
| `work_item_id` | UUID/ULID | FK | Element pracy |
| `event_id` | UUID/ULID | FK | Zdarzenie, które spowodowało zmianę |
| `from_status` | varchar |  | Poprzedni status |
| `to_status` | varchar |  | Nowy status |
| `from_person_id` | UUID/ULID | FK | Poprzedni właściciel |
| `to_person_id` | UUID/ULID | FK | Nowy właściciel |
| `occurred_at` | timestamptz |  | Czas zmiany |

Relacje:

- Primary Key: `transition_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `work_item_id` -> `work.work_items.work_item_id`.
- Foreign Key: `event_id` -> `events.normalized_events.event_id`.
- Foreign Key: `from_person_id` -> `identity.people.person_id`.
- Foreign Key: `to_person_id` -> `identity.people.person_id`.

## `events.raw_events`

Surowe zdarzenia po redakcji danych wrażliwych. Retencja krótka.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `raw_event_id` | UUID/ULID | PK | ID raw eventu |
| `tenant_id` | UUID/ULID | FK | Klient |
| `connection_id` | UUID/ULID | FK | Integracja |
| `source` | varchar |  | slack, jira, github itd. |
| `source_event_id` | varchar |  | ID zdarzenia w źródle |
| `received_at` | timestamptz |  | Czas odbioru |
| `occurred_at` | timestamptz |  | Czas zdarzenia |
| `payload_redacted` | jsonb |  | Payload po redakcji |
| `content_policy` | jsonb |  | Informacja, co usunięto |
| `processing_status` | varchar |  | pending, processed, failed |

Relacje:

- Primary Key: `raw_event_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `connection_id` -> `integrations.connections.connection_id`.
- Unique: `(tenant_id, source, source_event_id)`.

## `events.normalized_events`

Znormalizowane zdarzenia w formacie OrgMRI.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `event_id` | UUID/ULID | PK | ID zdarzenia OrgMRI |
| `raw_event_id` | UUID/ULID | FK | Raw event |
| `tenant_id` | UUID/ULID | FK | Klient |
| `source` | varchar |  | System źródłowy |
| `event_type` | varchar |  | status_changed, review_requested itd. |
| `actor_person_id` | UUID/ULID | FK | Osoba wykonująca akcję |
| `target_type` | varchar |  | issue, pr, meeting, message |
| `target_id` | varchar |  | ID celu zdarzenia |
| `project_id` | UUID/ULID | FK | Projekt, jeśli znany |
| `occurred_at` | timestamptz |  | Czas zdarzenia |
| `attributes` | jsonb |  | Bezpieczne metadane |
| `created_at` | timestamptz |  | Data zapisu |

Relacje:

- Primary Key: `event_id`.
- Foreign Key: `raw_event_id` -> `events.raw_events.raw_event_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `actor_person_id` -> `identity.people.person_id`.
- Foreign Key: `project_id` -> `work.projects.project_id`.

## `insights.decision_points`

Wykryte punkty decyzyjne i okresy oczekiwania.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `decision_id` | UUID/ULID | PK | ID decyzji |
| `tenant_id` | UUID/ULID | FK | Klient |
| `project_id` | UUID/ULID | FK | Projekt |
| `work_item_id` | UUID/ULID | FK | Element pracy |
| `requested_by_person_id` | UUID/ULID | FK | Kto potrzebował decyzji |
| `requested_from_person_id` | UUID/ULID | FK | Od kogo oczekiwano decyzji |
| `decision_type` | varchar |  | product, technical, security, legal |
| `status` | varchar |  | open, resolved, expired |
| `opened_at` | timestamptz |  | Początek oczekiwania |
| `resolved_at` | timestamptz |  | Koniec oczekiwania |
| `confidence` | numeric |  | Pewność klasyfikacji |

Relacje:

- Primary Key: `decision_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `project_id` -> `work.projects.project_id`.
- Foreign Key: `work_item_id` -> `work.work_items.work_item_id`.
- Foreign Key: `requested_by_person_id` -> `identity.people.person_id`.
- Foreign Key: `requested_from_person_id` -> `identity.people.person_id`.

## `insights.bottlenecks`

Zatory decyzyjne wykryte przez analitykę.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `bottleneck_id` | UUID/ULID | PK | ID zatoru |
| `tenant_id` | UUID/ULID | FK | Klient |
| `entity_type` | varchar |  | person, team, process, meeting |
| `entity_id` | varchar |  | ID encji |
| `severity` | varchar |  | low, medium, high, critical |
| `score` | numeric |  | Wynik zatoru |
| `metric_window_start` | timestamptz |  | Początek okna |
| `metric_window_end` | timestamptz |  | Koniec okna |
| `summary` | text |  | Opis dla dashboardu |
| `evidence` | jsonb |  | Dowody bez treści prywatnej |
| `created_at` | timestamptz |  | Data wykrycia |

Relacje:

- Primary Key: `bottleneck_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- `entity_id` jest polimorficzne, więc nie ma jednego klasycznego Foreign Key.

## `insights.bus_factor_risks`

Ryzyka pojedynczych punktów awarii.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `risk_id` | UUID/ULID | PK | ID ryzyka |
| `tenant_id` | UUID/ULID | FK | Klient |
| `area_type` | varchar |  | team, process, project, repository |
| `area_id` | varchar |  | ID obszaru |
| `critical_person_id` | UUID/ULID | FK | Osoba krytyczna |
| `risk_score` | numeric |  | Wynik ryzyka |
| `reason` | text |  | Uzasadnienie |
| `evidence` | jsonb |  | Dowody |
| `created_at` | timestamptz |  | Data wykrycia |

Relacje:

- Primary Key: `risk_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `critical_person_id` -> `identity.people.person_id`.

## `insights.recommendations`

Rekomendacje działań.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `recommendation_id` | UUID/ULID | PK | ID rekomendacji |
| `tenant_id` | UUID/ULID | FK | Klient |
| `related_insight_type` | varchar |  | bottleneck, bus_factor, shadow_org |
| `related_insight_id` | UUID/ULID |  | ID insightu |
| `title` | varchar |  | Tytuł |
| `description` | text |  | Opis |
| `expected_impact` | jsonb |  | Szacowany wpływ |
| `status` | varchar |  | proposed, accepted, dismissed |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `recommendation_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- `related_insight_id` jest polimorficzne.

## `simulation.scenarios`

Scenariusze reorganizacji i Digital Twin.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `scenario_id` | UUID/ULID | PK | ID scenariusza |
| `tenant_id` | UUID/ULID | FK | Klient |
| `created_by_user_id` | UUID/ULID | FK | Autor |
| `name` | varchar |  | Nazwa scenariusza |
| `description` | text |  | Opis |
| `baseline_snapshot_id` | UUID/ULID | FK | Snapshot grafu |
| `operations` | jsonb |  | Lista zmian do zasymulowania |
| `status` | varchar |  | draft, running, completed, failed |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `scenario_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `created_by_user_id` -> `app.users.user_id`.
- Foreign Key: `baseline_snapshot_id` -> `graph.graph_snapshots.snapshot_id`.

## `simulation.results`

Wyniki symulacji.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `result_id` | UUID/ULID | PK | ID wyniku |
| `scenario_id` | UUID/ULID | FK | Scenariusz |
| `tenant_id` | UUID/ULID | FK | Klient |
| `status` | varchar |  | completed, failed |
| `decision_latency_delta` | numeric |  | Zmiana opóźnienia decyzyjnego |
| `bottleneck_delta` | numeric |  | Zmiana zatorów |
| `bus_factor_delta` | numeric |  | Zmiana ryzyka bus factor |
| `confidence` | numeric |  | Pewność symulacji |
| `result_payload` | jsonb |  | Pełny wynik |
| `created_at` | timestamptz |  | Data wyniku |

Relacje:

- Primary Key: `result_id`.
- Foreign Key: `scenario_id` -> `simulation.scenarios.scenario_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.

## `graph.graph_snapshots`

Snapshoty grafu używane przez symulacje i raporty historyczne.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `snapshot_id` | UUID/ULID | PK | ID snapshotu |
| `tenant_id` | UUID/ULID | FK | Klient |
| `graph_version` | varchar |  | Wersja modelu grafu |
| `snapshot_at` | timestamptz |  | Moment snapshotu |
| `node_count` | int |  | Liczba węzłów |
| `edge_count` | int |  | Liczba relacji |
| `storage_ref` | varchar |  | Referencja do S3/MinIO |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `snapshot_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.

## `files.objects`

Indeks plików w object storage.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `object_id` | UUID/ULID | PK | ID obiektu |
| `tenant_id` | UUID/ULID | FK | Klient |
| `bucket` | varchar |  | Bucket |
| `object_key` | varchar |  | Ścieżka obiektu |
| `object_type` | varchar |  | report, export, snapshot |
| `content_type` | varchar |  | MIME type |
| `size_bytes` | bigint |  | Rozmiar |
| `checksum` | varchar |  | Suma kontrolna |
| `created_by_user_id` | UUID/ULID | FK | Autor |
| `created_at` | timestamptz |  | Data utworzenia |

Relacje:

- Primary Key: `object_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `created_by_user_id` -> `app.users.user_id`.
- Unique: `(bucket, object_key)`.

## `audit.audit_logs`

Audyt działań użytkowników i systemu.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `audit_log_id` | UUID/ULID | PK | ID wpisu |
| `tenant_id` | UUID/ULID | FK | Klient |
| `actor_user_id` | UUID/ULID | FK | Użytkownik |
| `action` | varchar |  | Typ akcji |
| `entity_type` | varchar |  | Typ obiektu |
| `entity_id` | varchar |  | ID obiektu |
| `ip_address` | inet |  | IP |
| `user_agent` | text |  | User agent |
| `metadata` | jsonb |  | Metadane |
| `created_at` | timestamptz |  | Data akcji |

Relacje:

- Primary Key: `audit_log_id`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `actor_user_id` -> `app.users.user_id`.

# TimescaleDB - metryki czasowe

TimescaleDB może działać jako rozszerzenie PostgreSQL. Najlepiej używać go dla danych, które są często dopisywane, agregowane po czasie i analizowane trendami.

## `metrics.decision_latency_points`

Hypertable po `measured_at`.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `metric_id` | UUID/ULID | PK | ID punktu metryki |
| `tenant_id` | UUID/ULID | FK | Klient |
| `measured_at` | timestamptz | Partition Key | Czas pomiaru |
| `entity_type` | varchar |  | tenant, team, person, project, process |
| `entity_id` | varchar |  | ID encji |
| `decision_type` | varchar |  | product, technical, security itd. |
| `p50_latency_seconds` | bigint |  | Mediana |
| `p95_latency_seconds` | bigint |  | P95 |
| `avg_latency_seconds` | bigint |  | Średnia |
| `sample_count` | int |  | Liczba próbek |

Relacje:

- Primary Key: `(metric_id, measured_at)`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- `entity_id` jest polimorficzne.

## `metrics.flow_health_scores`

Historia wskaźnika zdrowia przepływu.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `score_id` | UUID/ULID | PK | ID wyniku |
| `tenant_id` | UUID/ULID | FK | Klient |
| `measured_at` | timestamptz | Partition Key | Czas pomiaru |
| `entity_type` | varchar |  | tenant, team, project |
| `entity_id` | varchar |  | ID encji |
| `score` | numeric |  | Wynik 0-100 |
| `components` | jsonb |  | Składowe wyniku |

Relacje:

- Primary Key: `(score_id, measured_at)`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.

## `metrics.connector_health`

Stan integracji i pipeline.

| Kolumna | Typ | Klucz | Opis |
| --- | --- | --- | --- |
| `connector_health_id` | UUID/ULID | PK | ID metryki |
| `tenant_id` | UUID/ULID | FK | Klient |
| `connection_id` | UUID/ULID | FK | Integracja |
| `measured_at` | timestamptz | Partition Key | Czas pomiaru |
| `events_received` | int |  | Eventy odebrane |
| `events_failed` | int |  | Eventy błędne |
| `last_success_at` | timestamptz |  | Ostatni sukces |
| `lag_seconds` | int |  | Opóźnienie przetwarzania |

Relacje:

- Primary Key: `(connector_health_id, measured_at)`.
- Foreign Key: `tenant_id` -> `app.tenants.tenant_id`.
- Foreign Key: `connection_id` -> `integrations.connections.connection_id`.

## Neo4j / Amazon Neptune - baza grafowa

Baza grafowa przechowuje rzeczywistą strukturę przepływów. W Neo4j nie ma klasycznych Foreign Key. Relacje są krawędziami grafu, a odpowiednikiem Primary Key jest unique constraint na właściwości węzła.

## Węzły grafu

| Węzeł | Primary Key logiczny | Opis |
| --- | --- | --- |
| `Tenant` | `tenant_id` | Klient |
| `Person` | `person_id` | Osoba w organizacji |
| `Team` | `team_id` | Zespół |
| `Project` | `project_id` | Projekt |
| `WorkItem` | `work_item_id` | Ticket, issue, PR, task |
| `Decision` | `decision_id` | Punkt decyzyjny |
| `Meeting` | `meeting_id` | Spotkanie |
| `Repository` | `repository_id` | Repozytorium |
| `Process` | `process_id` | Proces organizacyjny |

Przykładowe constrainty:

```cypher
CREATE CONSTRAINT tenant_id_unique IF NOT EXISTS
FOR (t:Tenant) REQUIRE t.tenant_id IS UNIQUE;

CREATE CONSTRAINT person_id_unique IF NOT EXISTS
FOR (p:Person) REQUIRE p.person_id IS UNIQUE;

CREATE CONSTRAINT work_item_id_unique IF NOT EXISTS
FOR (w:WorkItem) REQUIRE w.work_item_id IS UNIQUE;

CREATE CONSTRAINT decision_id_unique IF NOT EXISTS
FOR (d:Decision) REQUIRE d.decision_id IS UNIQUE;
```

## Relacje grafu

| Relacja | Od | Do | Znaczenie |
| --- | --- | --- | --- |
| `BELONGS_TO` | `Person` | `Team` | Osoba należy do zespołu |
| `REPORTS_TO` | `Person` | `Person` | Oficjalna relacja managera |
| `OWNS` | `Person/Team` | `Project/WorkItem/Process` | Własność |
| `ASSIGNED_TO` | `WorkItem` | `Person` | Przypisanie pracy |
| `REQUESTED_BY` | `Decision` | `Person` | Kto potrzebuje decyzji |
| `REQUESTED_DECISION_FROM` | `Decision` | `Person` | Od kogo oczekuje się decyzji |
| `BLOCKS` | `Person/Team/WorkItem` | `WorkItem/Project` | Blokada |
| `DEPENDS_ON` | `WorkItem/Project` | `WorkItem/Project/Team` | Zależność |
| `REVIEWED_BY` | `WorkItem` | `Person` | Review |
| `APPROVED_BY` | `Decision/WorkItem` | `Person` | Akceptacja |
| `PARTICIPATED_IN` | `Person` | `Meeting` | Udział w spotkaniu |
| `INFLUENCES` | `Person` | `Person/Team/Process` | Wyliczona relacja wpływu |

Każda relacja powinna mieć właściwości:

- `tenant_id`,
- `source`,
- `confidence`,
- `created_at`,
- `ended_at`,
- `evidence_event_ids`.

## Jak działa graf

1. `graph-builder` czyta `events.normalized_events` albo topic `orgmri.normalized.events`.
2. Tworzy lub aktualizuje węzły `Person`, `Team`, `Project`, `WorkItem`, `Decision`.
3. Dodaje relacje czasowe, np. `REQUESTED_DECISION_FROM`, `BLOCKS`, `REVIEWED_BY`.
4. Analytics liczy centrality, bottleneck score, bus factor i shadow organization.
5. Wyniki wracają do PostgreSQL jako insighty i do TimescaleDB jako metryki.

# Redis - cache i dane krótkotrwałe

Redis nie jest źródłem prawdy. Służy do przyspieszania działania systemu.

| Klucz | Typ | TTL | Opis |
| --- | --- | --- | --- |
| `session:{session_id}` | hash/string | 1-24h | Sesja użytkownika |
| `rate:{tenant_id}:{route}` | counter | 1m | Rate limit API |
| `webhook_dedupe:{source}:{source_event_id}` | string | 24-72h | Szybka deduplikacja webhooków |
| `oauth_state:{state}` | string | 10m | Stan OAuth |
| `dashboard:{tenant_id}:{hash}` | json | 5-15m | Cache dashboardu |
| `lock:graph-build:{tenant_id}` | lock | 30m | Lock budowy grafu |
| `connector_cursor:{connection_id}` | string/json | długi | Cursor synchronizacji |

Primary Key i Foreign Key:

- Redis nie ma klasycznych PK/FK.
- Kluczem jest pełna nazwa rekordu, np. `session:{session_id}`.
- Spójność z PostgreSQL kontroluje aplikacja.

## S3 / MinIO - object storage

Object storage przechowuje pliki, których nie warto trzymać w PostgreSQL.

| Bucket | Zawartość |
| --- | --- |
| `orgmri-reports` | PDF, board deck, eksporty |
| `orgmri-graph-snapshots` | Eksporty i snapshoty grafu |
| `orgmri-simulation-results` | Pełne wyniki symulacji |
| `orgmri-raw-archives` | Opcjonalne archiwum raw payloadów po redakcji |

Indeks tych plików jest w tabeli `files.objects`, gdzie Primary Key to `object_id`, a Foreign Key do klienta to `tenant_id`.

# Kafka / Redpanda - strumień zdarzeń

Kafka/Redpanda przechowuje uporządkowany log zdarzeń. Nie ma klasycznych tabel, Primary Key ani Foreign Key. `message key` służy do partycjonowania i deduplikacji.

| Topic | Message key | Wartość | Retencja |
| --- | --- | --- | --- |
| `orgmri.raw.slack` | `tenant_id + source_event_id` | Raw Slack event po redakcji | 7-30 dni |
| `orgmri.raw.github` | `tenant_id + source_event_id` | Raw GitHub event po redakcji | 7-30 dni |
| `orgmri.raw.jira` | `tenant_id + source_event_id` | Raw Jira event po redakcji | 7-30 dni |
| `orgmri.raw.msgraph` | `tenant_id + source_event_id` | Raw Microsoft Graph event | 7-30 dni |
| `orgmri.raw.google` | `tenant_id + source_event_id` | Raw Google Workspace event | 7-30 dni |
| `orgmri.normalized.events` | `tenant_id + event_id` | `OrgEvent` | 30-180 dni |
| `orgmri.graph.commands` | `tenant_id + command_id` | Komendy aktualizacji grafu | 30 dni |
| `orgmri.analytics.metrics` | `tenant_id + metric_id` | Wyniki analityki | 90-365 dni |
| `orgmri.alerts` | `tenant_id + alert_id` | Alerty do wysłania | 30 dni |
| `orgmri.dead-letter` | `tenant_id + source_event_id` | Błędne zdarzenia | 30-90 dni |

## Minimalny schemat MVP

Do pierwszego MVP wystarczy:

- `app.tenants`
- `app.users`
- `app.roles`
- `app.user_roles`
- `identity.teams`
- `identity.people`
- `identity.external_identities`
- `integrations.connections`
- `integrations.oauth_tokens`
- `integrations.webhook_endpoints`
- `events.raw_events`
- `events.normalized_events`
- `work.projects`
- `work.work_items`
- `work.work_item_transitions`
- `insights.decision_points`
- `insights.bottlenecks`
- `audit.audit_logs`
- `metrics.decision_latency_points`
- Neo4j: `Person`, `Team`, `Project`, `WorkItem`, `Decision`
- Redis: dedupe webhooków, cache dashboardów, OAuth state
- Kafka: raw topics, normalized events, dead-letter

## Najważniejsze indeksy SQL

```sql
CREATE INDEX idx_people_tenant_team
ON identity.people (tenant_id, team_id);

CREATE INDEX idx_external_identity_lookup
ON identity.external_identities (tenant_id, source, source_user_id);

CREATE INDEX idx_raw_events_dedupe
ON events.raw_events (tenant_id, source, source_event_id);

CREATE INDEX idx_normalized_events_time
ON events.normalized_events (tenant_id, occurred_at DESC);

CREATE INDEX idx_normalized_events_actor
ON events.normalized_events (tenant_id, actor_person_id, occurred_at DESC);

CREATE INDEX idx_work_items_source
ON work.work_items (tenant_id, source, source_item_id);

CREATE INDEX idx_work_item_transitions_time
ON work.work_item_transitions (tenant_id, work_item_id, occurred_at);

CREATE INDEX idx_decision_points_open
ON insights.decision_points (tenant_id, status, opened_at);

CREATE INDEX idx_bottlenecks_window
ON insights.bottlenecks (tenant_id, metric_window_end DESC, severity);
```

## Retencja danych

| Dane | Retencja MVP | Retencja enterprise |
| --- | --- | --- |
| Raw events | 7-30 dni | konfigurowalne |
| Normalized events | 12 miesięcy | 24 miesiące |
| Metryki TimescaleDB | 24 miesiące | 36+ miesięcy |
| Insighty | 24 miesiące | 36+ miesięcy |
| Audit logs | 12 miesięcy | 3-7 lat |
| Raporty PDF | 12 miesięcy | według polityki klienta |
| Snapshoty grafu | 3-12 miesięcy | według polityki klienta |

## Bezpieczeństwo danych

- Każde zapytanie aplikacyjne musi filtrować po `tenant_id`.
- Tokeny OAuth powinny być w Vault/KMS, nie jawnie w PostgreSQL.
- `payload_redacted` nie może zawierać prywatnych treści wiadomości w trybie domyślnym.
- Dostęp analityczny powinien używać widoków albo repliki read-only.
- Eksporty, raporty i uruchomienia symulacji muszą trafiać do `audit.audit_logs`.
- Dane osobowe powinny być oddzielone logicznie od metryk i insightów.
