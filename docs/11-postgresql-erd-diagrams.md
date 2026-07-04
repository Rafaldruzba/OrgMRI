# OrgMRI - diagramy ERD PostgreSQL

Ten dokument pokazuje tabele PostgreSQL/TimescaleDB jako diagramy ERD. Diagramy są zapisane w Mermaid, więc GitHub wyświetli je jako grafikę.

Legenda:

- `PK` - Primary Key.
- `FK` - Foreign Key.
- `UK` - Unique Key.
- `jsonb` - dane strukturalne bez osobnej tabeli.
- `entity_type + entity_id` - relacja polimorficzna walidowana w aplikacji.

## Mapa schematów PostgreSQL

```mermaid
flowchart LR
    app["app<br/>tenant, users, roles"]
    identity["identity<br/>people, teams, identities"]
    integrations["integrations<br/>connections, tokens, webhooks"]
    work["work<br/>projects, work items"]
    events["events<br/>raw + normalized events"]
    insights["insights<br/>decisions, bottlenecks, risks"]
    simulation["simulation<br/>scenarios + results"]
    graph_schema["graph<br/>graph snapshots"]
    files["files<br/>object index"]
    audit["audit<br/>audit logs"]
    metrics["metrics<br/>TimescaleDB hypertables"]

    app --> identity
    app --> integrations
    identity --> work
    integrations --> events
    work --> events
    events --> insights
    identity --> insights
    work --> insights
    graph_schema --> simulation
    app --> files
    app --> audit
    app --> metrics
    integrations --> metrics
```

## Diagram 1: App, Users, Roles, Identity

```mermaid
erDiagram
    app_tenants {
        UUID tenant_id PK
        varchar name
        varchar slug UK
        varchar plan
        varchar region
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    app_users {
        UUID user_id PK
        UUID tenant_id FK
        varchar email
        varchar display_name
        varchar status
        timestamptz last_login_at
        timestamptz created_at
    }

    app_roles {
        UUID role_id PK
        UUID tenant_id FK
        varchar name
        jsonb permissions
        timestamptz created_at
    }

    app_user_roles {
        UUID user_id PK,FK
        UUID role_id PK,FK
        UUID tenant_id FK
        timestamptz assigned_at
    }

    identity_teams {
        UUID team_id PK
        UUID tenant_id FK
        UUID parent_team_id FK
        varchar name
        varchar type
        timestamptz created_at
        timestamptz updated_at
    }

    identity_people {
        UUID person_id PK
        UUID tenant_id FK
        UUID team_id FK
        UUID manager_person_id FK
        varchar employee_external_id
        varchar email UK
        varchar display_name
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    identity_external_identities {
        UUID external_identity_id PK
        UUID tenant_id FK
        UUID person_id FK
        varchar source
        varchar source_user_id
        varchar source_email
        numeric confidence
        timestamptz created_at
    }

    app_tenants ||--o{ app_users : tenant_id
    app_tenants ||--o{ app_roles : tenant_id
    app_users ||--o{ app_user_roles : user_id
    app_roles ||--o{ app_user_roles : role_id
    app_tenants ||--o{ app_user_roles : tenant_id

    app_tenants ||--o{ identity_teams : tenant_id
    identity_teams ||--o{ identity_teams : parent_team_id
    app_tenants ||--o{ identity_people : tenant_id
    identity_teams ||--o{ identity_people : team_id
    identity_people ||--o{ identity_people : manager_person_id
    identity_people ||--o{ identity_external_identities : person_id
    app_tenants ||--o{ identity_external_identities : tenant_id
```

## Diagram 2: Integrations And Events

```mermaid
erDiagram
    app_tenants {
        UUID tenant_id PK
        varchar name
    }

    app_users {
        UUID user_id PK
        UUID tenant_id FK
        varchar email
    }

    identity_people {
        UUID person_id PK
        UUID tenant_id FK
        varchar email
    }

    integrations_connections {
        UUID connection_id PK
        UUID tenant_id FK
        UUID created_by_user_id FK
        varchar provider
        varchar display_name
        varchar status
        jsonb scopes
        jsonb settings
        timestamptz created_at
        timestamptz updated_at
    }

    integrations_oauth_tokens {
        UUID token_id PK
        UUID connection_id FK
        UUID tenant_id FK
        varchar secret_ref
        varchar token_type
        timestamptz expires_at
        timestamptz last_rotated_at
        timestamptz created_at
    }

    integrations_webhook_endpoints {
        UUID webhook_endpoint_id PK
        UUID connection_id FK
        UUID tenant_id FK
        varchar provider
        varchar external_webhook_id
        varchar url_path
        varchar secret_ref
        varchar status
        timestamptz created_at
    }

    work_projects {
        UUID project_id PK
        UUID tenant_id FK
        varchar source
        varchar source_project_id
        varchar name
    }

    events_raw_events {
        UUID raw_event_id PK
        UUID tenant_id FK
        UUID connection_id FK
        varchar source
        varchar source_event_id UK
        timestamptz received_at
        timestamptz occurred_at
        jsonb payload_redacted
        jsonb content_policy
        varchar processing_status
    }

    events_normalized_events {
        UUID event_id PK
        UUID raw_event_id FK
        UUID tenant_id FK
        UUID actor_person_id FK
        UUID project_id FK
        varchar source
        varchar event_type
        varchar target_type
        varchar target_id
        timestamptz occurred_at
        jsonb attributes
        timestamptz created_at
    }

    app_tenants ||--o{ integrations_connections : tenant_id
    app_users ||--o{ integrations_connections : created_by_user_id
    integrations_connections ||--o{ integrations_oauth_tokens : connection_id
    app_tenants ||--o{ integrations_oauth_tokens : tenant_id
    integrations_connections ||--o{ integrations_webhook_endpoints : connection_id
    app_tenants ||--o{ integrations_webhook_endpoints : tenant_id

    integrations_connections ||--o{ events_raw_events : connection_id
    app_tenants ||--o{ events_raw_events : tenant_id
    events_raw_events ||--o{ events_normalized_events : raw_event_id
    app_tenants ||--o{ events_normalized_events : tenant_id
    identity_people ||--o{ events_normalized_events : actor_person_id
    work_projects ||--o{ events_normalized_events : project_id
```

## Diagram 3: Work, Transitions, Decisions, Insights

```mermaid
erDiagram
    app_tenants {
        UUID tenant_id PK
        varchar name
    }

    identity_teams {
        UUID team_id PK
        UUID tenant_id FK
        varchar name
    }

    identity_people {
        UUID person_id PK
        UUID tenant_id FK
        UUID team_id FK
        varchar email
    }

    work_projects {
        UUID project_id PK
        UUID tenant_id FK
        UUID owner_team_id FK
        varchar source
        varchar source_project_id UK
        varchar name
        varchar status
        timestamptz created_at
    }

    work_work_items {
        UUID work_item_id PK
        UUID tenant_id FK
        UUID project_id FK
        UUID assignee_person_id FK
        varchar source
        varchar source_item_id UK
        varchar type
        varchar title_hash
        varchar status
        timestamptz created_at_source
        timestamptz closed_at_source
        timestamptz updated_at
    }

    events_normalized_events {
        UUID event_id PK
        UUID tenant_id FK
        UUID actor_person_id FK
        UUID project_id FK
        varchar event_type
        timestamptz occurred_at
    }

    work_work_item_transitions {
        UUID transition_id PK
        UUID tenant_id FK
        UUID work_item_id FK
        UUID event_id FK
        UUID from_person_id FK
        UUID to_person_id FK
        varchar from_status
        varchar to_status
        timestamptz occurred_at
    }

    insights_decision_points {
        UUID decision_id PK
        UUID tenant_id FK
        UUID project_id FK
        UUID work_item_id FK
        UUID requested_by_person_id FK
        UUID requested_from_person_id FK
        varchar decision_type
        varchar status
        timestamptz opened_at
        timestamptz resolved_at
        numeric confidence
    }

    insights_bottlenecks {
        UUID bottleneck_id PK
        UUID tenant_id FK
        varchar entity_type
        varchar entity_id
        varchar severity
        numeric score
        timestamptz metric_window_start
        timestamptz metric_window_end
        text summary
        jsonb evidence
        timestamptz created_at
    }

    insights_bus_factor_risks {
        UUID risk_id PK
        UUID tenant_id FK
        UUID critical_person_id FK
        varchar area_type
        varchar area_id
        numeric risk_score
        text reason
        jsonb evidence
        timestamptz created_at
    }

    insights_recommendations {
        UUID recommendation_id PK
        UUID tenant_id FK
        varchar related_insight_type
        UUID related_insight_id
        varchar title
        text description
        jsonb expected_impact
        varchar status
        timestamptz created_at
    }

    app_tenants ||--o{ identity_teams : tenant_id
    app_tenants ||--o{ identity_people : tenant_id
    identity_teams ||--o{ identity_people : team_id

    app_tenants ||--o{ work_projects : tenant_id
    identity_teams ||--o{ work_projects : owner_team_id
    work_projects ||--o{ work_work_items : project_id
    identity_people ||--o{ work_work_items : assignee_person_id

    work_work_items ||--o{ work_work_item_transitions : work_item_id
    events_normalized_events ||--o{ work_work_item_transitions : event_id
    identity_people ||--o{ work_work_item_transitions : from_person_id
    identity_people ||--o{ work_work_item_transitions : to_person_id

    work_projects ||--o{ insights_decision_points : project_id
    work_work_items ||--o{ insights_decision_points : work_item_id
    identity_people ||--o{ insights_decision_points : requested_by_person_id
    identity_people ||--o{ insights_decision_points : requested_from_person_id

    app_tenants ||--o{ insights_bottlenecks : tenant_id
    app_tenants ||--o{ insights_bus_factor_risks : tenant_id
    identity_people ||--o{ insights_bus_factor_risks : critical_person_id
    app_tenants ||--o{ insights_recommendations : tenant_id
```

## Diagram 4: Graph Snapshots, Simulations, Files, Audit

```mermaid
erDiagram
    app_tenants {
        UUID tenant_id PK
        varchar name
    }

    app_users {
        UUID user_id PK
        UUID tenant_id FK
        varchar email
    }

    graph_graph_snapshots {
        UUID snapshot_id PK
        UUID tenant_id FK
        varchar graph_version
        timestamptz snapshot_at
        int node_count
        int edge_count
        varchar storage_ref
        timestamptz created_at
    }

    simulation_scenarios {
        UUID scenario_id PK
        UUID tenant_id FK
        UUID created_by_user_id FK
        UUID baseline_snapshot_id FK
        varchar name
        text description
        jsonb operations
        varchar status
        timestamptz created_at
    }

    simulation_results {
        UUID result_id PK
        UUID scenario_id FK
        UUID tenant_id FK
        varchar status
        numeric decision_latency_delta
        numeric bottleneck_delta
        numeric bus_factor_delta
        numeric confidence
        jsonb result_payload
        timestamptz created_at
    }

    files_objects {
        UUID object_id PK
        UUID tenant_id FK
        UUID created_by_user_id FK
        varchar bucket
        varchar object_key UK
        varchar object_type
        varchar content_type
        bigint size_bytes
        varchar checksum
        timestamptz created_at
    }

    audit_audit_logs {
        UUID audit_log_id PK
        UUID tenant_id FK
        UUID actor_user_id FK
        varchar action
        varchar entity_type
        varchar entity_id
        inet ip_address
        text user_agent
        jsonb metadata
        timestamptz created_at
    }

    app_tenants ||--o{ graph_graph_snapshots : tenant_id
    graph_graph_snapshots ||--o{ simulation_scenarios : baseline_snapshot_id
    app_tenants ||--o{ simulation_scenarios : tenant_id
    app_users ||--o{ simulation_scenarios : created_by_user_id
    simulation_scenarios ||--o{ simulation_results : scenario_id
    app_tenants ||--o{ simulation_results : tenant_id

    app_tenants ||--o{ files_objects : tenant_id
    app_users ||--o{ files_objects : created_by_user_id
    app_tenants ||--o{ audit_audit_logs : tenant_id
    app_users ||--o{ audit_audit_logs : actor_user_id
```

## Diagram 5: TimescaleDB Metrics

TimescaleDB działa jako rozszerzenie PostgreSQL. Poniższe tabele są hypertables, najczęściej partycjonowane po `measured_at`.

```mermaid
erDiagram
    app_tenants {
        UUID tenant_id PK
        varchar name
    }

    integrations_connections {
        UUID connection_id PK
        UUID tenant_id FK
        varchar provider
        varchar status
    }

    metrics_decision_latency_points {
        UUID metric_id PK
        UUID tenant_id FK
        timestamptz measured_at PK
        varchar entity_type
        varchar entity_id
        varchar decision_type
        bigint p50_latency_seconds
        bigint p95_latency_seconds
        bigint avg_latency_seconds
        int sample_count
    }

    metrics_flow_health_scores {
        UUID score_id PK
        UUID tenant_id FK
        timestamptz measured_at PK
        varchar entity_type
        varchar entity_id
        numeric score
        jsonb components
    }

    metrics_connector_health {
        UUID connector_health_id PK
        UUID tenant_id FK
        UUID connection_id FK
        timestamptz measured_at PK
        int events_received
        int events_failed
        timestamptz last_success_at
        int lag_seconds
    }

    app_tenants ||--o{ metrics_decision_latency_points : tenant_id
    app_tenants ||--o{ metrics_flow_health_scores : tenant_id
    app_tenants ||--o{ integrations_connections : tenant_id
    integrations_connections ||--o{ metrics_connector_health : connection_id
    app_tenants ||--o{ metrics_connector_health : tenant_id
```

## Diagram 6: Pełny widok zależności PostgreSQL

Ten diagram jest mniej szczegółowy, ale pokazuje wszystkie najważniejsze relacje między tabelami.

```mermaid
erDiagram
    app_tenants ||--o{ app_users : tenant_id
    app_tenants ||--o{ app_roles : tenant_id
    app_users ||--o{ app_user_roles : user_id
    app_roles ||--o{ app_user_roles : role_id

    app_tenants ||--o{ identity_teams : tenant_id
    identity_teams ||--o{ identity_teams : parent_team_id
    identity_teams ||--o{ identity_people : team_id
    identity_people ||--o{ identity_people : manager_person_id
    identity_people ||--o{ identity_external_identities : person_id

    app_tenants ||--o{ integrations_connections : tenant_id
    app_users ||--o{ integrations_connections : created_by_user_id
    integrations_connections ||--o{ integrations_oauth_tokens : connection_id
    integrations_connections ||--o{ integrations_webhook_endpoints : connection_id
    integrations_connections ||--o{ events_raw_events : connection_id

    events_raw_events ||--o{ events_normalized_events : raw_event_id
    identity_people ||--o{ events_normalized_events : actor_person_id

    identity_teams ||--o{ work_projects : owner_team_id
    work_projects ||--o{ work_work_items : project_id
    identity_people ||--o{ work_work_items : assignee_person_id
    work_work_items ||--o{ work_work_item_transitions : work_item_id
    events_normalized_events ||--o{ work_work_item_transitions : event_id

    work_projects ||--o{ insights_decision_points : project_id
    work_work_items ||--o{ insights_decision_points : work_item_id
    identity_people ||--o{ insights_decision_points : requested_by_person_id
    identity_people ||--o{ insights_decision_points : requested_from_person_id
    identity_people ||--o{ insights_bus_factor_risks : critical_person_id
    app_tenants ||--o{ insights_bottlenecks : tenant_id
    app_tenants ||--o{ insights_recommendations : tenant_id

    app_tenants ||--o{ graph_graph_snapshots : tenant_id
    graph_graph_snapshots ||--o{ simulation_scenarios : baseline_snapshot_id
    app_users ||--o{ simulation_scenarios : created_by_user_id
    simulation_scenarios ||--o{ simulation_results : scenario_id

    app_users ||--o{ files_objects : created_by_user_id
    app_users ||--o{ audit_audit_logs : actor_user_id
    integrations_connections ||--o{ metrics_connector_health : connection_id
    app_tenants ||--o{ metrics_decision_latency_points : tenant_id
    app_tenants ||--o{ metrics_flow_health_scores : tenant_id
```

## Jak tego używać

Najlepszy sposób czytania:

1. Zacząć od mapy schematów.
2. Przejść przez diagramy 1-5 jako moduły bazy.
3. Użyć diagramu 6 jako szybkiego widoku całego PostgreSQL.
4. Szczegółowe opisy kolumn i retencji sprawdzić w [10-database-design.md](10-database-design.md).
