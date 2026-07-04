# OrgMRI - dokumentacja dla sponsora/fundora

## Jednozdaniowy opis

OrgMRI to platforma, która pokazuje przepływ decyzji w firmie i wykrywa niewidzialne zatory organizacyjne, zanim spowolnią projekty, przychód i wzrost.

## Teza inwestycyjna

Firmy inwestują ogromne środki w narzędzia do zarządzania zadaniami, komunikacji i raportowania, ale nadal nie wiedzą, dlaczego organizacja faktycznie zwalnia. Jira pokazuje status ticketu. Slack pokazuje rozmowy. BI pokazuje KPI. Żadne z tych narzędzi nie pokazuje pełnego przepływu decyzji przez organizację.

OrgMRI tworzy nową kategorię produktu: **Decision Flow Intelligence**.

## Problem biznesowy

W organizacji 200 osób CEO pyta: "Dlaczego wdrożenie trwa 6 miesięcy?". Odpowiedzi są sprzeczne:

- manager mówi: brakuje ludzi,
- programista mówi: brakuje decyzji,
- sprzedaż mówi: brakuje produktu,
- produkt mówi: brakuje wymagań.

Każdy widzi fragment procesu. Nikt nie widzi systemu.

Konsekwencje:

- błędne decyzje rekrutacyjne,
- niepotrzebne reorganizacje,
- przeciążenie kluczowych osób,
- rosnące koszty operacyjne,
- utrata tempa wdrożeń,
- spadek morale i zaufania do zarządu.

## Rozwiązanie

OrgMRI integruje się z narzędziami pracy: Slack, Microsoft Teams, Jira, GitHub, kalendarze i mail. Następnie buduje graf zdarzeń:

```text
Osoba A -> decyzja -> Osoba B -> akceptacja -> Osoba C -> realizacja
```

Po miesiącu system może pokazać:

- 38% projektów zatrzymuje się u 4 osób,
- średni czas pracy nad zadaniem wynosi 3 godziny, ale średni czas oczekiwania na decyzję wynosi 11 dni,
- jeden nieformalny ekspert jest zależnością dla 27% krytycznych procesów,
- oficjalna struktura raportowania nie pokrywa się z rzeczywistą strukturą wpływu.

## Dlaczego teraz

Kategoria staje się możliwa dzięki połączeniu:

- event streamingu,
- grafowych baz danych,
- analityki sieci organizacyjnych,
- modeli AI do klasyfikacji zdarzeń i generowania interpretacji,
- dojrzałych API narzędzi pracy.

10 lat temu koszt integracji i analizy grafów organizacyjnych był zbyt wysoki. Dzisiaj można zbudować system działający blisko czasu rzeczywistego, bez analizowania treści wiadomości.

## Dla kogo

Pierwszy segment:

- firmy technologiczne 150-1500 osób,
- organizacje produktowo-inżynieryjne,
- firmy SaaS po fazie szybkiego wzrostu,
- organizacje po fuzji, reorganizacji lub wejściu na nowe rynki.

Kupujący:

- CEO,
- COO,
- Chief of Staff,
- VP Operations,
- VP Engineering,
- HR/People Analytics,
- fundusze PE/VC wspierające spółki portfelowe.

## Wartość dla sponsora

OrgMRI pomaga sponsorowi odpowiedzieć na pytania:

- gdzie organizacja naprawdę traci czas,
- czy problemem jest brak ludzi, brak decyzji czy błędna struktura,
- które osoby są krytyczne operacyjnie,
- jak zmiana struktury wpłynie na tempo realizacji,
- jakie działania poprawią przepustowość decyzyjną.

## Przykładowe wyniki dla klienta

Wynik po 30 dniach:

- mapa 10 największych zatorów decyzyjnych,
- ranking procesów z najwyższym czasem oczekiwania,
- identyfikacja krytycznych osób i zespołów,
- analiza różnicy między pracą aktywną a czekaniem,
- rekomendacje zmian rytmu decyzyjnego.

Wynik po 90 dniach:

- symulacje reorganizacji,
- alerty ryzyka odejścia kluczowej osoby,
- wskaźniki zdrowia decyzyjnego organizacji,
- raport dla zarządu i rady nadzorczej.

## Model biznesowy

Proponowany model SaaS B2B:

- cena bazowa za organizację,
- opłata per aktywny pracownik analizowany w grafie,
- płatne moduły enterprise: Digital Twin, symulator reorganizacji, compliance, on-prem/private cloud,
- płatne wdrożenie i konsulting analityczny.

Przykładowe pakiety:

| Pakiet | Segment | Zakres |
| --- | --- | --- |
| Pilot | 100-300 osób | 3 integracje, dashboard, raport 30-dniowy |
| Growth | 300-1000 osób | pełne integracje, alerty, bus factor, shadow org |
| Enterprise | 1000+ osób | Digital Twin, symulator, private cloud, SSO, DLP |

## Ryzyka i odpowiedzi

| Ryzyko | Odpowiedź produktu |
| --- | --- |
| Obawy pracowników o monitoring | Metadane zamiast treści, anonimizacja, agregacja i jasna polityka użycia |
| Trudność integracji | Start od Jira + Slack/GitHub, potem rozszerzenie na Teams, Google/Microsoft Workspace |
| Fałszywe wnioski | System pokazuje hipotezy z poziomem pewności, a nie arbitralne oceny ludzi |
| Wrażliwe dane organizacyjne | Szyfrowanie, tenant isolation, RBAC, audyt, retencja i opcja private cloud |
| Długi cykl sprzedaży enterprise | Pilot 30-45 dni z konkretnym raportem zarządczym |

## MVP dla sponsora

Najmniejszy produkt wart finansowania:

1. Integracje: Jira, Slack, GitHub.
2. Ingestion pipeline i normalizacja zdarzeń.
3. Graf osób, ticketów, PR-ów, decyzji i oczekiwań.
4. Dashboard decision latency.
5. Bottleneck detector.
6. Raport PDF/board deck dla zarządu po 30 dniach.

## Mierniki sukcesu pilota

- minimum 80% aktywnych projektów pokrytych zdarzeniami,
- wykrycie co najmniej 3 mierzalnych zatorów decyzyjnych,
- rozdzielenie czasu pracy od czasu oczekiwania dla wybranych procesów,
- rekomendacje możliwe do wdrożenia w ciągu 2 tygodni,
- akceptacja sponsora na rozszerzenie do 90 dni.

