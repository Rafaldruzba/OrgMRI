# OrgMRI - model danych i analityka grafowa

## Model domenowy

OrgMRI reprezentuje organizację jako graf czasowy.

### Węzły

| Węzeł | Opis |
| --- | --- |
| `Person` | osoba w organizacji |
| `Team` | zespół lub dział |
| `Project` | projekt, inicjatywa, epic |
| `WorkItem` | ticket, issue, PR, task |
| `Decision` | punkt decyzyjny wykryty z przepływu |
| `Approval` | akceptacja, review, sign-off |
| `Meeting` | spotkanie |
| `Channel` | kanał komunikacyjny |
| `Repository` | repozytorium kodu |
| `Process` | proces biznesowy lub operacyjny |

### Krawędzie

| Krawędź | Znaczenie |
| --- | --- |
| `OWNS` | osoba/zespół jest właścicielem elementu |
| `ASSIGNED_TO` | element przypisany do osoby |
| `REQUESTED_FROM` | decyzja lub review oczekuje od osoby |
| `APPROVED_BY` | zatwierdzone przez osobę |
| `BLOCKED_BY` | element blokowany przez osobę/proces/element |
| `MENTIONED` | osoba została oznaczona w przepływie |
| `REVIEWED_BY` | PR/ticket reviewed by |
| `DEPENDS_ON` | zależność między elementami |
| `ESCALATED_TO` | eskalacja do osoby/roli |
| `PARTICIPATED_IN` | udział w spotkaniu |
| `INFLUENCES` | wyliczona relacja wpływu |

## Czas i stan

Graf jest wersjonowany w czasie. Każda krawędź ma:

- `created_at`,
- `ended_at`,
- `source`,
- `confidence`,
- `tenant_id`,
- `evidence_event_ids`.

Pozwala to odtworzyć stan organizacji dla dowolnego dnia i porównać trendy.

## Decision latency

### Definicja

Decision latency to czas między momentem, w którym praca wymaga decyzji, a momentem, w którym decyzja lub akceptacja faktycznie następuje.

### Kategorie oczekiwania

- oczekiwanie na decyzję produktową,
- oczekiwanie na review techniczne,
- oczekiwanie na akceptację managera,
- oczekiwanie na klienta,
- oczekiwanie na zależność innego zespołu,
- oczekiwanie na spotkanie,
- oczekiwanie na release window,
- brak właściciela.

## Decision Flow Health

Proponowany wskaźnik syntetyczny:

```text
Decision Flow Health =
  100
  - penalty(p95_decision_latency)
  - penalty(bottleneck_concentration)
  - penalty(bus_factor_risk)
  - penalty(cross_team_handoff_count)
  - penalty(stale_work_items)
  + bonus(decision_distribution)
```

Wskaźnik nie ocenia pojedynczych pracowników. Służy do monitorowania przepustowości systemu organizacyjnego.

## Bottleneck score

Przykładowa formuła:

```text
bottleneck_score(person) =
  normalized(betweenness_centrality)
  * normalized(queue_time_at_person)
  * normalized(number_of_blocked_projects)
  * confidence_factor
```

Interpretacja:

- wysoka centralność sama w sobie nie jest problemem,
- problemem jest wysoka centralność połączona z długą kolejką oczekiwania.

## Bus factor score

Przykładowa formuła:

```text
bus_factor_risk(area) =
  critical_process_dependency
  * knowledge_concentration
  * lack_of_alternate_paths
  * recent_load_increase
```

Wynik jest prezentowany jako ryzyko procesu, nie jako ocena osoby.

## Shadow organization

System porównuje:

- oficjalne relacje manager-pracownik z HRIS,
- rzeczywiste relacje pytanie-odpowiedź,
- relacje review/approval,
- relacje eskalacji,
- zależności projektowe.

Wynik:

- nieformalni liderzy,
- centra wiedzy,
- brokerzy między zespołami,
- zespoły izolowane,
- konflikty między oficjalną a rzeczywistą strukturą.

## Symulator reorganizacji

### Wejście

- aktualny graf organizacji,
- snapshot procesów,
- historyczne metryki opóźnień,
- scenariusz zmian.

### Operacje scenariusza

```json
{
  "scenario_name": "Split Sales Enterprise and SMB",
  "operations": [
    {
      "type": "split_team",
      "team_id": "sales",
      "new_teams": ["sales_enterprise", "sales_smb"]
    },
    {
      "type": "move_person",
      "person_id": "person_123",
      "to_team": "sales_enterprise"
    }
  ]
}
```

### Wyjście

- przewidywana zmiana latency,
- nowe bottlenecks,
- zmiana bus factor,
- zmiana liczby handoffów,
- confidence score,
- rekomendacje.

## AI w OrgMRI

AI nie jest używane do inwazyjnej oceny treści rozmów. Główne zastosowania:

- klasyfikacja typu zdarzenia z metadanych,
- wyjaśnianie wyników grafowych w języku biznesowym,
- wykrywanie anomalii,
- generowanie rekomendacji procesowych,
- tworzenie raportów dla zarządu,
- symulacje scenariuszy.

Treść wiadomości może być używana tylko w trybie opt-in, po anonimizacji i z kontrolą retencji.

