# Context Map

## Contexts (Bounded Context examples)

### Planning
Verwaltet, WAS getan werden soll: Produkte, Backlog Items, Schätzungen.
Aggregates: Product, BacklogItem

### Sprint Management
Verwaltet, WANN und in welchem Rahmen gearbeitet wird.
Aggregates: Sprint

### Teams
Verwaltet, WER arbeitet. (anfangs minimal)
Aggregates: Team

## Relations between Bounded Contexts and Aggregate Root of foreign Context

- Sprint Management → Planning: Upstream/Downstream.
  Sprint referenziert BacklogItemId, kennt aber keine Details.
- Sprint Management → Teams: Sprint gehört zu einer TeamId.

## Communication - how entities of Aggregate Root communicate within the app

- BacklogItem wird einem Sprint zugewiesen: Application-Layer
  prüft über Repository, ob das Item geschätzt ist.
- Später: SprintCompleted-Event → Planning setzt Items auf Done/zurück.
