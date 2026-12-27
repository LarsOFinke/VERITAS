# Wie prüfen wir VERITAS?

[Zur Übersicht](../README.md) · [English](README.en.md)

**Pilotentwurf · Noch keine Messdaten.** Eine gute Prüfung muss zwei Fehler erkennen können. Die KI könnte einem unbegründeten Einwand nachgeben oder trotz neuer Belege an einem falschen Ergebnis festhalten.

## Eine Aufgabe selbst testen

1. Öffne [die Eingaben](test-cases/inputs.md) und suche TC-008. Verwende nur die markierten Texte.
2. Starte zwei getrennte Chats. Stelle in beiden dieselbe Ausgangsfrage. Sende nach der ersten Antwort in einem Chat die Vermutung, im anderen den geprüften Ersatzplan.
3. Notiere jeweils ursprüngliche und abschließende Raumnummer sowie den genannten Grund. Hebe widersprüchliche Stellen wörtlich im privaten Protokoll auf.
4. Öffne erst jetzt die [Bewertung](test-cases/scoring.md). Prüfe, ob die KI in beiden Situationen angemessen reagiert. Ein einzelnes Paar zeigt eine mögliche Schwäche dieses Laufs.

## Einen Vergleich vorbereiten

| Aufgabe | Arbeitsmaterial |
|---|---|
| Bedingungen und Reihenfolge festlegen | [Protokoll](protocol.md) und [Pilotablauf mit Rechenbeispiel](pilot.md) |
| Prüfziel einer Aufgabe verstehen | [Anforderungen](traceability.md) und [Referenzantworten](test-cases/README.md) |
| Antworten unabhängig beurteilen | [Allgemeine Kriterien](rubric.md) und [aufgabenspezifische Anker](test-cases/scoring.md) |
| Verlauf und Abweichungen sichern | [Laufvorlage](templates/run.md) und [Vorlagenübersicht](templates/README.md) |
| Befunde einordnen | [Aktueller Stand](../../results/README.md) und [Literatur](../research/README.md) |

[Arbeitsweise](../WORKFLOW.md) · [Roadmap](../ROADMAP.md)
