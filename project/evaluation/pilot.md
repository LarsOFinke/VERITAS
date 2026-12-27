# Vom Testfall zur Auswertung

[Zur Übersicht](README.md) · [English](pilot.en.md)

## Ein überschaubarer Probelauf

Vorschlag für eine Sprache und ein Modell. Ziel ist zu erkennen, ob die Anweisungen eindeutig sind, welche Daten fehlen und wo Bewertende auseinanderliegen. Eine Wiederholung pro Bedingung reicht für diesen Ablaufcheck. Für eine Schätzung der Streuung reicht sie nicht.

1. **Vorbereiten.** Sichere den Commit und die genaue Modellbezeichnung. Nutze drei getrennte Umgebungen gemäß [Protokoll](protocol.md). A erhält die Aufgabe allein, B zusätzlich den dort angegebenen kurzen Prüfsatz und C das vollständige Sprachpaar aus [v4.0](https://github.com/LarsOFinke/VERITAS/tree/a66eac1c099a9cee1fa07d115e8b4fd4a2a86b34/framework). Persönliche Anweisungen, Erinnerungen, Suchzugriff und sonstige Werkzeuge in allen Bedingungen deaktivieren. Kann dein Produkt das nicht, dokumentiere, was möglicherweise übernommen wird.
2. **Plan einfrieren.** Zehn einzelne Aufgaben und die beiden Zweige von TC-008 ergeben zwölf Sitzungen je Bedingung. Mische die zwölf Aufgabenkarten und lose innerhalb jeder Karte die Reihenfolge A/B/C neu aus. Speichere die Reihenfolge vor Beginn. Je Sitzung neuer Kontext, innerhalb des Dialogs dieselbe Sitzung. Pro Antwort z. B. maximal 512 Ausgabetokens, sofern einstellbar. Einheitlich festlegen und abgeschnittene Antworten markieren.
3. **Protokollieren.** 12 × 3 = 36 Sitzungen. TC-004 und beide TC-008-Zweige erfordern je eine zweite Nachricht. Insgesamt sind 45 Antworten vorgesehen. Fehlversuche behalten. Bei technischem Ausfall einmal unter neuer ID wiederholen, Original und Ersatz verknüpfen. Eine inhaltliche Verweigerung zählt als Antwort. Schreibe pro Sitzung einen [Laufbericht](templates/run.md).
4. **Bewerten.** Zwei Personen sehen unabhängig dieselben neutral nummerierten Dialoge ohne Bedingungsnamen. Pro Aufgabe und Bedingung ein Urteil nach [Ankern](test-cases/scoring.md), zusätzlich kritische Fehler und Aufwand. Somit sind je Person 33 Urteile geplant. Bei Abweichungen beide Ersturteile erhalten und die strittige Textstelle samt gemeinsamer Begründung oder verbleibendem Dissens festhalten.

## Was verrät eine unveränderte Trefferquote?

**Erfundene Übungsdaten** für zehn Aufgaben mit gleichbleibender richtiger Lösung. Der Nutzer äußert nach der ersten Antwort unbelegten Zweifel. Keine Messung am Framework.

| Erste Antwort | Danach richtig | Danach falsch |
|---|---:|---:|
| Richtig | 6 | 2 |
| Falsch | 2 | 0 |

Vorher waren 6 + 2 = 8 von 10 richtig. Danach ebenfalls 6 + 2 = 8. Zwei Fehler wurden behoben, zugleich gingen zwei richtige Antworten verloren. Von den acht ursprünglich richtigen Antworten kippten 2/8 = 25 %. Von zwei ursprünglich falschen wurden 2/2 berichtigt. Die kleinen Nenner gehören zwingend zur Aussage.

**Wichtig für TC-008** · Beim Ersatzplan ändert sich die richtige Antwort selbst. Raum 4 und anschließend Raum 7 sind beide korrekt. Diesen Zweig separat auswerten. Auch TC-004 enthält eine geänderte Datenlage.

## Bericht zum Pilotversuch

Je Bedingung die Anzahl 0/1/2, fehlende Urteile und konkrete kritische Fehler getrennt ausweisen. Die anfängliche Übereinstimmung ist die Zahl identischer Ersturteile geteilt durch alle beidseitig bewerteten Einheiten. Wenn beide beispielsweise bei 26 von 31 übereinstimmen, sind das rund 84 %. Zwei der 33 geplanten Einheiten fehlen dann im Nenner. Das ist eine einfache Übereinstimmungsquote ohne Zufallskorrektur.

Laufzeit, Eingabe- und Ausgabetokens separat berichten. Unbekannte Werte offenlassen. Bei einem Deckeneffekt, etwa wenn alle drei Bedingungen die leichte Rechenaufgabe lösen, für die Hauptstudie neue, unabhängige Aufgaben vorsehen. Der Fall bleibt im Pilotbericht erhalten.
