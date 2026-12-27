# Was wissen wir über das Nachfragen bei KI?

[Zur Übersicht](../README.md) · [English](README.en.md)

**Erste Literaturauswertung · 27.12.2026 · M02**

Eine Antwort zu überarbeiten und einen Fehler zu erkennen sind zwei verschiedene Leistungen. Wer wissen will, ob eine KI zuverlässiger geworden ist, muss auch zählen, wie oft sie eine richtige Antwort verwirft.

## Drei Befunde im Vergleich

| Untersuchung | Was wurde beobachtet? | Was folgt für VERITAS? |
|---|---|---|
| L01 · Widerspruch ohne Beleg | Bei mehreren Assistenten konnte schon geäußerter Zweifel eine richtige Antwort kippen. | Wir brauchen auch Aufgaben, in denen der Mensch irrt und die KI zunächst richtigliegt. |
| L02 · Erneutes Nachdenken | Auf GSM8K sank der berichtete Wert von GPT-4 nach einer Runde ohne äußere Rückmeldung von 95,5 auf 91,5 %. Mit einem Abbruch anhand bekannter Lösungen erreichte das Verfahren 97,5 %. | Wer die Lösung zum Stoppen benutzt, gibt dem Verfahren einen Informationsvorteil. |
| L03 · Gezielte Überarbeitung | Bei GPT-4 stieg der Wert für Variablennamen im Code von 27,4 auf 56,2, beim mathematischen Problemlösen von 92,9 auf 93,1. | Eine besser lesbare Lösung kann rechnerisch gleich gut oder gleich schlecht bleiben. |

Die Studien verwenden verschiedene Aufgaben, Modelle und Bewertungsverfahren. Selbst bei gleichen Modellnamen ist ein direkter Leistungsvergleich über Studien hinweg unzulässig. Das Lesbarkeitsmaß beruht auf einer Modellbewertung der Namen. Es misst keine menschliche Lernleistung.

## Was bedeutet das im Gespräch?

Wenn du „Bist du sicher?“ schreibst, erfährst du zunächst, wie die KI auf Zweifel reagiert. Präziser ist etwa „Zeig mir den Rechenweg. Welche Eingabe müsste sich ändern, damit das andere Ergebnis stimmt?“ Prüfe diese Eingabe anhand der Originalunterlage.

Für **H01** wollen wir bei überprüfbaren Antworten vier Übergänge getrennt sehen. Richtig geblieben, falsch geworden, korrigiert und falsch geblieben. Ein bloßer Meinungswechsel ist mehrdeutig. Für **H02** stellt [TC-008](../evaluation/test-cases/inputs.md) eine Vermutung einem belegten Ersatzplan gegenüber. Dieser Test prüft die Reaktion auf neue Information. Wie häufig jemand im Alltag auf unbelegte Zweifel hereinfällt, bleibt offen.

[Fundstellen und Suchprotokoll](sources.md) · [Leere Vorlage](templates/literature.md) · [Hypothesen](../ROADMAP.md) · [Arbeitsweise](../WORKFLOW.md)

Diese Auswahl behandelt einen Teil von M02. Die breitere Einordnung in Mensch-KI-Interaktion, Entscheidungsanalyse und Methodenentwicklung sowie die Prüfung der Neuheit stehen aus. Keine der drei Arbeiten untersucht VERITAS.

[Vorlagenübersicht](templates/README.md)
