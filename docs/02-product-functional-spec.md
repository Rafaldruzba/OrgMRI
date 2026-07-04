# OrgMRI - opis produktu i funkcjonalności

## Cel produktu

OrgMRI ma pokazać przepływ decyzji w organizacji, mierzyć opóźnienie decyzyjne i symulować wpływ zmian strukturalnych na tempo działania firmy.

Produkt odpowiada na cztery pytania:

1. Gdzie praca czeka?
2. Na kogo lub na co czeka?
3. Czy to problem ludzi, procesu, struktury czy wiedzy?
4. Co stanie się po zmianie organizacyjnej?

## Role użytkowników

| Rola | Potrzeba | Dostęp |
| --- | --- | --- |
| CEO/COO | Widzieć zatory i wpływ na cele firmy | dashboard executive, symulacje, raporty |
| Chief of Staff | Monitorować przepływ decyzji | dashboard operacyjny, alerty, eksporty |
| VP/Director | Poprawiać przepustowość zespołów | widok zespołów, procesów, zależności |
| People/HR Analytics | Widzieć bus factor i ryzyka wiedzy | widok ryzyka, agregacje, bez treści |
| Admin IT/Security | Zarządzać integracjami i zgodami | panel admina, audyt, polityki |

## Moduł 1: Decision Flow MRI

### Cel

Pokazać, jak decyzje, akceptacje, zależności i prace przepływają między osobami, zespołami i narzędziami.

### Dane wejściowe

- przypisania i zmiany statusów w Jira,
- wzmianki, reakcje, wątki i metadata kanałów w Slack/Teams,
- review, merge, komentarze i statusy PR w GitHub,
- spotkania, uczestnicy i czasy w kalendarzach,
- nagłówki maili i relacje odpowiedzi w poczcie, jeśli klient włączy moduł.

### Dane wyjściowe

- graf osób i zależności,
- ścieżki decyzyjne,
- lista zatorów,
- mapa procesów z największym czasem oczekiwania,
- wskaźnik Decision Flow Health.

### Przykładowe metryki

- median decision latency,
- p95 decision latency,
- liczba handoffów per projekt,
- liczba zależności cross-team,
- czas od pytania do odpowiedzi,
- czas od gotowości PR do zatwierdzenia,
- czas od "blocked" do odblokowania.

## Moduł 2: Decision Latency Analytics

### Cel

Oddzielić realny czas pracy od czasu oczekiwania.

### Przykład

Ticket trwał w Jira 11 dni. OrgMRI rozkłada go na:

- praca aktywna: 3 godziny,
- oczekiwanie na decyzję produktową: 6 dni,
- oczekiwanie na review: 3 dni,
- oczekiwanie na release window: 2 dni.

### Funkcje

- timeline zdarzeń,
- automatyczne wykrywanie okresów bez aktywności,
- klasyfikacja typu czekania,
- porównanie zespołów i procesów,
- trend tygodniowy/miesięczny.

## Moduł 3: Decision Bottleneck Detector

### Cel

Wykrywać osoby, zespoły i rytuały, na których nieproporcjonalnie często zatrzymuje się praca.

### Algorytmy

- centrality analysis,
- betweenness centrality,
- queue delay analysis,
- dependency fan-in/fan-out,
- anomaly detection na opóźnieniach.

### Wyniki

System może pokazać:

- "38% projektów zatrzymuje się u 4 osób",
- "Zespół Platform ma p95 opóźnienia decyzyjnego 9 dni",
- "Review bezpieczeństwa jest wąskim gardłem dla 31% inicjatyw enterprise".

## Moduł 4: Reorganization Simulator

### Cel

Pozwolić zarządowi testować reorganizacje przed wdrożeniem.

### Scenariusze

- odejście osoby,
- awans osoby,
- dodanie managera,
- podział działu,
- połączenie zespołów,
- zmiana właściciela procesu,
- zatrudnienie nowej roli,
- zmiana rytmu decyzyjnego.

### Dane wyjściowe

- prognozowana zmiana decision latency,
- wpływ na projekty krytyczne,
- wpływ na bus factor,
- wpływ na liczbę handoffów,
- ryzyko przeciążenia osób.

### Przykłady komunikatów

- "Zwolnienie tej osoby może spowolnić proces release o 17%."
- "Dodanie technical product ownera skraca oczekiwanie cross-team o szacowane 12%."
- "Podział działu sprzedaży może skrócić czas decyzyjny o 23%, ale zwiększa liczbę handoffów o 8%."

## Moduł 5: Bus Factor Detector

### Cel

Wykryć pojedyncze punkty awarii organizacyjnej.

### Sygnały

- wysoka centralność osoby,
- częste kierowanie pytań do jednej osoby,
- brak alternatywnych ścieżek wiedzy,
- wiele procesów zależnych od jednej roli,
- wysoki udział w odblokowywaniu ticketów i PR-ów.

### Wyniki

- lista krytycznych osób i obszarów,
- mapa zastępowalności wiedzy,
- rekomendacje dokumentacji i delegowania,
- alerty ryzyka dla procesów.

## Moduł 6: Shadow Organization Map

### Cel

Pokazać rzeczywistą strukturę wpływu i przepływu wiedzy.

### Porównanie

Oficjalna struktura:

```text
CEO -> Dyrektor -> Manager -> Pracownik
```

Rzeczywista struktura:

```text
Pracownik -> Tomek -> Magda -> decyzja
```

### Funkcje

- mapa nieformalnych liderów,
- analiza przepływu wiedzy między zespołami,
- porównanie org chart vs graph influence,
- wykrywanie shadow managers,
- wykrywanie izolowanych zespołów.

## Moduł 7: Organizational Digital Twin

### Cel

Zbudować cyfrowego bliźniaka organizacji do symulowania wzrostu, kryzysów i zmian strategicznych.

### Symulacje

- wzrost zatrudnienia o 300 osób,
- wejście na nowy rynek,
- przejęcie konkurenta,
- redukcja kosztów,
- odejście kluczowych ludzi,
- zmiana struktury sprzedaży,
- centralizacja/decentralizacja decyzji.

### Wyniki

- prognoza wąskich gardeł,
- rekomendowane role do zatrudnienia,
- ryzyka organizacyjne,
- koszt opóźnień,
- scenariusze best/base/worst case.

## Dashboardy

### Executive Dashboard

- Decision Flow Health,
- top 10 bottlenecks,
- trend decision latency,
- ryzyka bus factor,
- wpływ opóźnień na projekty strategiczne.

### Operations Dashboard

- procesy,
- zależności,
- handoffy,
- czasy oczekiwania,
- alerty.

### Team Dashboard

- zależności zespołu,
- blokery,
- review latency,
- cross-team wait time,
- rekomendacje.

### Simulation Workspace

- wybór scenariusza,
- edycja struktury,
- uruchomienie symulacji,
- porównanie wyników,
- eksport do PDF.

