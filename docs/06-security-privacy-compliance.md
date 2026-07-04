# OrgMRI - bezpieczeństwo, prywatność i compliance

## Zasady

OrgMRI dotyka wrażliwego obszaru: sposobu działania organizacji. Dlatego produkt musi być budowany jako system zaufania, nie jako narzędzie nadzoru.

Zasady projektowe:

- minimalizacja danych,
- domyślny brak analizy treści,
- agregacja wyników,
- wyjaśnialność metryk,
- kontrola klienta nad retencją,
- audyt wszystkich dostępów,
- oddzielenie tenantów,
- prawo do wyłączenia źródeł danych.

## Dane zbierane domyślnie

- identyfikatory użytkowników w systemach źródłowych,
- mapowanie do osoby w organizacji,
- timestampy,
- typy zdarzeń,
- relacje między elementami pracy,
- statusy i zmiany statusów,
- uczestnicy spotkań,
- struktura zespołów,
- identyfikatory ticketów, PR-ów, projektów i kanałów.

## Dane niezbierane domyślnie

- body wiadomości Slack/Teams,
- body maili,
- treść dokumentów,
- treść kodu,
- prywatne wiadomości bez wyraźnego opt-in,
- dane spoza skonfigurowanych workspace'ów.

## Tryby prywatności

| Tryb | Opis | Dla kogo |
| --- | --- | --- |
| Metadata Only | Tylko metadane i relacje | domyślny SaaS |
| Redacted Content | Treść przetwarzana chwilowo i odrzucana | zaawansowana klasyfikacja |
| Private Cloud | Dane zostają w środowisku klienta | enterprise |
| On-Prem | Pełna kontrola infrastruktury klienta | regulowane branże |

## Kontrola dostępu

- SSO przez OIDC/SAML,
- SCIM provisioning,
- RBAC per tenant,
- role: Admin, Executive, Analyst, Team Viewer, Security Auditor,
- ograniczenie widoczności danych osobowych,
- widoki agregowane dla executive dashboardów.

## Szyfrowanie

- TLS 1.2+ dla ruchu,
- szyfrowanie danych w spoczynku,
- KMS per środowisko,
- oddzielne klucze tenantów dla enterprise,
- tokeny OAuth w Vault/KMS,
- rotacja sekretów.

## Audyt

System rejestruje:

- logowania,
- eksporty,
- zmiany konfiguracji integracji,
- dostęp do danych szczegółowych,
- uruchomienie symulacji,
- zmiany polityk retencji,
- błędy integracji.

## Retencja

Proponowane domyślne wartości:

- raw webhook payload: 7-30 dni,
- normalized events: 12-24 miesiące,
- metryki agregowane: 36 miesięcy,
- raporty: zgodnie z polityką klienta,
- tokeny: do odwołania integracji.

## Compliance

Docelowo:

- SOC 2 Type II,
- ISO 27001,
- GDPR,
- DPA dla klientów UE,
- DPIA template,
- data residency dla UE/US,
- enterprise audit logs.

## Anty-patterny produktu

OrgMRI nie powinien:

- rankingować "najlepszych" i "najgorszych" pracowników,
- służyć do indywidualnego micromanagementu,
- pokazywać prywatnych rozmów,
- oceniać intencji ludzi,
- automatycznie rekomendować zwolnień,
- ukrywać metodologii scoringu.

## Komunikacja wewnętrzna u klienta

Przed pilotażem klient powinien poinformować pracowników:

- jakie dane są analizowane,
- czego system nie analizuje,
- po co system jest wdrażany,
- kto ma dostęp do wyników,
- jakie są zasady retencji,
- jak zgłaszać pytania i zastrzeżenia.

