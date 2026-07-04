# OrgMRI - integracje API

## Zasada integracji

OrgMRI zbiera metadane zdarzeń i relacje przepływu, a nie treść pracy. Każda integracja powinna mieć:

- minimalne wymagane scope,
- oddzielny tenant context,
- walidację podpisów webhooków,
- idempotencję,
- retry i dead-letter queue,
- możliwość wyłączenia typów zdarzeń,
- mapowanie użytkowników do `org_person_id`.

## Slack

### Cel

Zbieranie sygnałów przepływu z kanałów, wątków, reakcji, mentionów i zdarzeń aplikacji.

### Mechanizm

- Slack App,
- OAuth 2.0,
- Events API,
- HTTP Request URL albo Socket Mode,
- podpisy requestów Slack Signing Secret.

### Zdarzenia użyteczne dla OrgMRI

- `message.channels`,
- `message.groups` po opt-in,
- `message.im` i `message.mpim` tylko w trybie enterprise opt-in,
- `reaction_added`,
- `app_mention`,
- `channel_created`,
- `channel_archive`,
- `member_joined_channel`,
- `user_change`.

### Dane wykorzystywane

- `event_id`,
- `event_time`,
- `team_id`,
- `channel_id`,
- `user_id`,
- `thread_ts`,
- typ zdarzenia,
- relacja odpowiedzi/wątku,
- reakcja jako sygnał akceptacji lub potwierdzenia, jeśli skonfigurowana.

### Uwagi prywatności

Tekst wiadomości powinien być domyślnie odrzucany lub hashowany po klasyfikacji metadanych. Analiza treści wymaga osobnej zgody klienta.

### Oficjalne źródło

Slack Events API: https://docs.slack.dev/apis/events-api/

## Microsoft Teams, Outlook, Calendar

### Cel

Zbieranie zdarzeń z Microsoft 365: Teams, Outlook Mail i Calendar.

### Mechanizm

- Microsoft Entra ID App Registration,
- OAuth 2.0 / client credentials,
- Microsoft Graph,
- change notifications/webhooks,
- delta queries dla synchronizacji.

### Zakresy funkcjonalne

- Teams: kanały, członkostwa, wiadomości kanałowe tam, gdzie polityki klienta na to pozwalają.
- Calendar: spotkania, uczestnicy, organizator, czas, zmiany terminu.
- Mail: nagłówki, relacje odpowiedzi, czasy odpowiedzi, bez treści wiadomości w trybie domyślnym.

### Przykładowe uprawnienia do omówienia z klientem

- `User.Read.All`,
- `Group.Read.All`,
- `Calendars.Read`,
- `Mail.ReadBasic`,
- `ChannelMessage.Read.All` tylko jeśli klient akceptuje taki zakres.

Finalne scope muszą być ustalone w zależności od polityk tenantowych i trybu wdrożenia.

### Dane wykorzystywane

- identyfikator użytkownika,
- identyfikator zespołu/kanału,
- identyfikator spotkania,
- uczestnicy spotkania,
- czas rozpoczęcia i zakończenia,
- organizator,
- relacje odpowiedzi mailowej,
- timestampy zmian.

### Oficjalne źródła

- Microsoft Graph overview: https://learn.microsoft.com/en-us/graph/overview
- Microsoft Graph change notifications: https://learn.microsoft.com/en-us/graph/api/resources/webhooks
- Microsoft Graph Teams overview: https://learn.microsoft.com/en-us/graph/teams-concept-overview

## Jira Cloud

### Cel

Pomiar przepływu pracy przez issue, statusy, przypisania, blokery, review i zależności.

### Mechanizm

- Atlassian OAuth 2.0 albo Atlassian Connect/Forge,
- Jira Cloud REST API v3,
- webhooks dla zmian issue,
- okresowa synchronizacja historyczna.

### Zdarzenia użyteczne

- issue created,
- issue updated,
- status changed,
- assignee changed,
- comment created bez pobierania treści,
- sprint started/completed,
- issue linked/unlinked,
- worklog created/updated, jeśli klient używa worklogów.

### Dane wykorzystywane

- issue key,
- project key,
- status,
- assignee,
- reporter,
- timestamps zmian,
- typ issue,
- priorytet,
- relacje blokowania,
- sprint/epic.

### Metryki

- czas w statusie,
- czas w `Blocked`,
- czas od `Ready for Review` do `Done`,
- liczba powrotów statusu,
- handoffy między zespołami,
- opóźnienia zależności.

### Oficjalne źródło

Jira Cloud REST API v3: https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/

## GitHub

### Cel

Pomiar przepływu decyzji technicznych: review, approvals, requested changes, merge, deployment.

### Mechanizm

- GitHub App,
- Webhooks,
- REST API,
- GraphQL API dla zapytań agregacyjnych,
- podpisy webhooków.

### Zdarzenia użyteczne

- `pull_request`,
- `pull_request_review`,
- `pull_request_review_comment`,
- `issues`,
- `issue_comment`,
- `push`,
- `check_run`,
- `check_suite`,
- `deployment`,
- `deployment_status`.

### Dane wykorzystywane

- repository id,
- PR id,
- autor,
- reviewerzy,
- czas otwarcia,
- czas pierwszego review,
- czas approval,
- czas merge,
- liczba zmian żądanych,
- status CI,
- relacje issue/PR.

### Metryki

- review latency,
- time to first review,
- time to approval,
- time to merge,
- liczba cykli poprawek,
- zależność od konkretnych reviewerów.

### Oficjalne źródło

GitHub Webhooks: https://docs.github.com/en/webhooks

## Google Workspace: Gmail i Calendar

### Cel

Zbieranie sygnałów przepływu z kalendarzy i poczty dla organizacji używających Google Workspace.

### Mechanizm

- Google Cloud Project,
- OAuth 2.0,
- Domain-wide delegation dla wdrożeń enterprise, jeśli klient akceptuje,
- Gmail API push notifications przez Cloud Pub/Sub,
- Calendar API push notifications.

### Dane wykorzystywane

- uczestnicy spotkań,
- organizator,
- czas spotkania,
- zmiany zaproszeń,
- relacje mailowe przez nagłówki i thread id,
- timestampy odpowiedzi.

### Ograniczenia

Gmail push notifications informują o zmianach skrzynki i wymagają późniejszej synchronizacji przez history API. Watch musi być odnawiany cyklicznie.

### Oficjalne źródła

- Gmail API push notifications: https://developers.google.com/workspace/gmail/api/guides/push
- Calendar API push notifications: https://developers.google.com/calendar/api/guides/push

## Kalendarze niezależne

### Obsługiwane warianty

- Microsoft Outlook Calendar przez Graph,
- Google Calendar przez Google API,
- ICS read-only feed dla prostych wdrożeń,
- CalDAV jako późniejszy adapter.

### Zdarzenia

- event created,
- event updated,
- event cancelled,
- attendee accepted/declined,
- organizer changed.

## Mail niezależny

### Obsługiwane warianty

- Microsoft Graph Mail,
- Gmail API,
- IMAP read-only jako adapter legacy.

### Domyślny zakres danych

- message id,
- thread id,
- sender,
- recipients,
- timestamp,
- in-reply-to,
- subject hash albo category hash,
- bez body.

## HRIS i org chart

### Cel

Porównać oficjalną strukturę organizacji z rzeczywistym grafem wpływu.

### Integracje docelowe

- Workday,
- BambooHR,
- HiBob,
- Personio,
- SAP SuccessFactors,
- CSV/SFTP dla MVP.

### Dane

- employee id,
- manager id,
- team,
- department,
- role,
- location,
- start date,
- end date, jeśli dotyczy.

## SSO i identity

### Cel

Bezpieczny dostęp do aplikacji i mapowanie użytkowników.

### Mechanizm

- SAML 2.0,
- OIDC,
- SCIM dla provisioningu,
- RBAC/ABAC.

### Dostawcy

- Microsoft Entra ID,
- Okta,
- Google Workspace,
- OneLogin.

## Wewnętrzne API OrgMRI

### Publiczne endpointy

```http
GET /v1/health
GET /v1/tenants/{tenantId}/decision-health
GET /v1/tenants/{tenantId}/bottlenecks
GET /v1/tenants/{tenantId}/people/{personId}/dependencies
POST /v1/tenants/{tenantId}/simulations
GET /v1/tenants/{tenantId}/simulations/{simulationId}
POST /v1/webhooks/slack
POST /v1/webhooks/github
POST /v1/webhooks/jira
POST /v1/webhooks/microsoft-graph
POST /v1/webhooks/google-pubsub
```

### Wewnętrzne event topics

```text
orgmri.raw.slack
orgmri.raw.github
orgmri.raw.jira
orgmri.raw.msgraph
orgmri.raw.google
orgmri.normalized.events
orgmri.graph.commands
orgmri.analytics.metrics
orgmri.alerts
```

