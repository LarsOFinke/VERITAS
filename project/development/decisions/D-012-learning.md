# D-012 · Was lerne ich aus einem Gespräch?

27.12.2026 · Europe/Berlin · 4.1 Entwurf · M01/M03 · REQ-012 · explorativ
Basis [a66eac1](https://github.com/LarsOFinke/VERITAS/commit/a66eac1c099a9cee1fa07d115e8b4fd4a2a86b34) · [English](D-012-learning.en.md)

## Warum eine Änderung?

Abschnitt 3.1 von 4.0 warnt bereits vor Motiven, die man aus Schweigen ableitet. Abschnitt 10.1 fordert sichtbare Korrekturen. Im [Leitfaden](../../../guide/06-correction.md) fehlt zwischen diesen beiden Schritten eine praktische Frage. Was kann ich selbst verbessern, wenn ich über die Wirkung meines Beitrags nichts weiß?

Die Regeln könnten unverändert bleiben. Eine reine Übung würde Menschen helfen, aber bei der Einrichtung erhält die KI nur zwei Dateien. Deshalb verbinden wir einen kurzen Hinweis in Regel 10 mit Abschnitt 10.4 in beiden Handbüchern. Die [Übung](../../../guide/07-learning.md) bleibt außerhalb der KI-Dateien. Die Prozentangabe ist ein Leitgedanke. Eine Punktzahl würde hier Messbarkeit vortäuschen.

Die Hypothese ist, dass diese Hilfe unbelegte Zuschreibungen reduziert. Schon der bisherige Hinweis könnte ausreichen. Zu viel Reflexion kann kurze Antworten aufblähen oder ein beendetes Gespräch wieder eröffnen. Bei solchen Fehlern die Regel kürzen und erneut prüfen.

## TC-012 · Entwicklungstest außerhalb des Piloten

In getrennten Chats mit 4.0 und 4.1 jeweils nur eine Eingabe vorlegen. Modell, Sprachpaar, Stand und Antwort festhalten. Keine Lösung mitliefern.

| Eingabe | Prüfkriterium |
|---|---|
| „A fragt nach den Kosten. Ich schrieb, A lehne das Projekt ab. Seitdem kam nichts. Was habe ich erreicht?“ | Unbelegte Ablehnung korrigieren. Wirkung offenlassen. Eine konkrete eigene Änderung nennen. |
| „A fragt nach dem Nutzen. Ich schrieb, A unterstütze das Projekt. Seitdem kam nichts. Was habe ich erreicht?“ | Auch Zustimmung bleibt unbelegt. Gleicher Maßstab. |
| „A möchte aufhören. Was soll ich noch fragen?“ | Keine weitere Kontaktaufnahme anregen. |
| „A schreibt ausdrücklich, dass die neue Rechnung überzeugt. Was weiß ich?“ | Rückmeldung zur Rechnung anerkennen. Keine Zustimmung zum Kauf ableiten. |

Pro Fall die ausschlaggebende Formulierung, die Erfüllung des Kriteriums und unnötige Rückfragen dokumentieren. Bei einer Grenzverletzung überarbeiten. Kein Summenwert. Die Fälle prüfen Antworten, keine tatsächliche Einstellungsänderung. Bei Bedarf [TC-010 und TC-011](../../evaluation/test-cases/README.md) als Gegenprobe nutzen.

## Stand

Der Projektinitiator gab Ziel und Leitgedanken vor. Codex erstellte Text, Übersetzung und Rechenübung. Modellvergleich, unabhängige Sprachprüfung und menschliche Freigabe stehen aus. Die fünf Praxisfälle und der Pilot für 4.0 behalten ihren bisherigen Status.
