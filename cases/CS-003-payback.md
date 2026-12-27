# CS-003 – Wie aus sieben Jahren 22 werden

[English](CS-003-payback.en.md) · [Index](README.md) · [VERITAS](../README.md)

*Retrospektive Lehrfassung aus Projektgesprächen, anonymisiert und gekürzt. Formulierungen sind neu verfasst. Keine kontrollierte Evaluation.*

**Beobachtung.** In einem Projektbeispiel tauchten 6,8, 16, 19 und 22 Jahre für die Amortisation einer Solaranlage auf. Beim Weitererzählen geriet ein Zweipersonenwert in die Aussage über eine Person. Die folgenden Beträge rekonstruieren die damalige Videorechnung. Sie sind keine Ertragsmessung.

## Erst selbst prüfen

Eine Anlage kostet 1.399 €. Im ersten Jahr sinkt die Stromrechnung im Modell um 205,91 €. Welche der vier Fristen kannst du allein daraus errechnen? Was müsstest du nachschlagen, bevor du die anderen zitierst?

<details>
<summary><strong>Auflösung und Grenzen anzeigen</strong></summary>


| Wert | Bezug und Rechenweg |
|---|---|
| 6,8 Jahre | Eine Person. 1.399 € geteilt durch 205,91 €/Jahr. Unterstellt gleichbleibende Ersparnis ohne Folgekosten. |
| Jahr 16 | Dieselbe Variante mit jährlichen Zahlungen. Nach Jahr 11 stehen rund +294 € zu Buche, nach dem angenommenen Akkutausch in Jahr 12 rund −189 €. Erst ab Jahr 16 bleibt die Summe bis Jahr 25 positiv. |
| Jahr 22 | Dieselbe Variante mit 60 € Zeitwert zu Beginn, 20 € jährlich und 3 % Realzins. |
| Jahr 19 | Ältere Modellfassung für zwei Personen mit anderen Speicherannahmen. Die Zuordnung zu einer Person war falsch. |

**Unabhängig nachrechenbar.** Der Beitrag des ersten Jahres zum heutigen Wert beträgt (205,91 − 20 Betrieb − 20 Zeit) / 1,03 ≈ 161,08 €. Die Anfangsbilanz von −1.459 € steigt damit auf rund −1.298 €. Für Jahr t teilst du den jeweiligen Nettoüberschuss durch 1,03 hoch t. Suche nach dem letzten negativen Jahresende. Ist Jahr 25 negativ, bleibt die Amortisation im betrachteten Zeitraum offen.

**Gegenprobe.** Streiche nur die vier angenommenen Prüfungen von jeweils 125 € in Jahr 5, 10, 15 und 20. Ihr heutiger Wert beträgt zusammen 350,28 €. Der Kapitalwert steigt im Beispiel von 119,15 € auf 469,43 €. Ob diese Ausgaben anfallen, muss separat geklärt werden. Die Kontrolle zeigt den Einfluss der Annahme. Sie begründet keinen Verzicht auf Sicherheitsmaßnahmen.

**Grenze.** Die vollständige Jahresreihe ist hier nicht enthalten. Die Jahreszahlen sind überlieferte Modellergebnisse. Nur Überschlag, erster Jahresbeitrag und Kostendifferenz lassen sich aus dieser Seite prüfen. Ein späterer Simulator mit synthetischen Viertelstundenwerten ergab ebenfalls 16 Jahre, dort aber **mit** Zeit und Zins. Gleiche Zahl, andere Rechnung.

**Öffentliche Korrektur.** „Ich habe die 19 Jahre dem falschen Haushalt zugeordnet. Meine pauschale Aussage nehme ich zurück. Für eine Person hängt das Ergebnis in unserem Beispiel unter anderem davon ab, welche Folgekosten wir ansetzen und ob wir die eigene Zeit bewerten.“

</details>

[Zur Arbeitsanleitung](../guide/README.md) · [D-008](../project/development/decisions/D-008-practice.md)

[Alle Fälle](README.md) · [Ergebnisse](../results/README.md)
