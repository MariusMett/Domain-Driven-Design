# BacklogItem (Aggregate Root)

## Zweck
Eine Arbeitseinheit im Product Backlog (Story, Bug, Task).

## Lebenszyklus
New → Refined → Ready → InSprint → Done
(zusätzlich: Cancelled aus jedem Zustand außer Done)

## Regeln
- Titel ist Pflicht, max. 200 Zeichen
- Story Points nur aus Fibonacci-Reihe (1,2,3,5,8,13,21)
- Nur geschätzte Items dürfen "Ready" werden
- Ein Item in "Done" ist unveränderlich
- Ein Item gehört genau zu einem Product

## Verhalten (fachlich)
- Erstellen, Titel/Beschreibung ändern
- Schätzen
- Als Ready markieren
- Abbrechen

## Events
- BacklogItemCreated, BacklogItemEstimated, BacklogItemMarkedReady

## Offene Fragen
- Darf ein Item aus InSprint zurück nach Ready?
