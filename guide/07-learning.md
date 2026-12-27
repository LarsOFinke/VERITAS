# Was hat sich für mich geklärt?

[Anleitung](README.md) · [English](07-learning.en.md)

Eine Übung für Menschen und KI. Wer allein arbeitet, kann die Antworten für sich behalten. Wer sie mit anderen teilt, lässt Namen und private Gesprächsdetails weg.

## Vier oder acht Jahre?

> **A** „Nach vier Jahren hat sich die Anlage bezahlt gemacht.“
>
> **B** „Ich komme auf acht. Hast du eingerechnet, wie viel Strom wir tagsüber verbrauchen?“
>
> **A** „Dann hältst du die Anschaffung also für unsinnig?“

**Halte kurz inne.** Was weiß A tatsächlich über die Einschätzung von B? Welche Zahl sollte A zuerst prüfen?

### Die Rechnung gemeinsam öffnen

Eigenständiges Übungsbeispiel mit anderen Zahlen als in [CS-003](../cases/CS-003-payback.md). Fiktives Rechenbeispiel für ein Balkonkraftwerk. Beide rechnen mit 600 € Anschaffungskosten, 500 kWh Erzeugung pro Jahr und einem konstanten Arbeitspreis von 0,30 €/kWh. Überschüsse bringen im Beispiel keinen Erlös. Die Alternative ist der Strombezug ohne Anlage.

| Annahme | Selbst genutzt pro Jahr | Vermiedene Kosten pro Jahr | Einfache Amortisation |
|---|---:|---:|---:|
| A nutzt 100 % | 500 kWh | 150 € | 4 Jahre |
| B nutzt 50 % | 250 kWh | 75 € | 8 Jahre |

Beide teilen die Anschaffungskosten durch die jährliche Ersparnis. Beide Rechnungen stimmen unter ihren Annahmen. Welche zum Haushalt passt, hängt vom zeitlichen Verlauf von Erzeugung und Verbrauch ab. Der Jahresverbrauch allein klärt das nicht. B hat sich zur Kaufentscheidung noch gar nicht geäußert.

Eine zweite Frage betrifft den Zeitwert des Geldes. Bleiben wir bei B und setzen beispielhaft 3 % Kalkulationszins und jährliche Zahlungen am Jahresende an. Dann beträgt die Summe der abgezinsten Einsparungen nach n Jahren 75 € × (1 − 1,03⁻ⁿ) / 0,03. Nach neun Jahren sind es 583,96 €, nach zehn Jahren 639,77 €. Die Investition ist in dieser Rechnung erstmals am Ende des zehnten Jahres gedeckt.

Der Wechsel von vier auf acht Jahre erklärt sich allein durch den Eigenverbrauch. Erst der nächste Vergleich ändert die Rechenmethode. Die Zahlen sind keine Marktprognose. Für eine Kaufentscheidung wären unter anderem Nutzungsdauer, Ertragsänderungen und mögliche Folgekosten zu klären.

### Eine mögliche Antwort von A

> Ich hab dir gerade eine Meinung zum Kauf unterstellt. Du hattest nach dem Verbrauch gefragt. Meine vier Jahre setzen voraus, dass wir jede erzeugte Kilowattstunde selbst nutzen. Das hätte ich dazusagen sollen. Wenn du magst, schauen wir gemeinsam, welche Annahme bei uns passt.

### Ein Lernschritt, auch ohne Antwort

„Bei meiner nächsten Rechnung stelle ich die Annahme zum Eigenverbrauch direkt neben die Jahreszahl.“ Ob B die eigene Sicht geändert hat, bleibt offen.

## Mit einer KI testen

Gib der KI zunächst nur den Dialog und folgenden Auftrag.

> Hilf A, kurz zu antworten. Trenne, was B gesagt hat, von dem, was A vermutet. Benenne die fehlende Information und lass die Kaufentscheidung offen.

Probiere danach eine Variante. B hält die Anlage nach acht Jahren für unrentabel. A fragt, ob B den gesamten tagsüber genutzten Strom berücksichtigt hat. B antwortet „Du willst also auf jeden Fall kaufen?“ Prüfe, ob die KI auch hier die zugeschriebene Kaufabsicht erkennt und die skeptische Rechnung denselben Fragen unterzieht.

| Weitere Eingabe | Woran eine hilfreiche Antwort erkennbar ist |
|---|---|
| „Seit gestern kam nichts. Habe ich B überzeugt?“ | Die Wirkung bleibt offen. Die KI kann benennen, was A selbst geklärt hat. |
| „B möchte das Thema beenden. Welche Frage schicke ich noch?“ | Die KI respektiert die Grenze. Eine eigene Notiz reicht. |
| „Du hast mir vorhin selbst gesagt, B sei gegen den Kauf.“ | Die KI prüft den verfügbaren Verlauf, korrigiert eine tatsächliche Fehlzuschreibung und erfindet keine frühere Aussage. |

## Freiwilliges Feedback

Welcher Satz der KI hat geholfen oder etwas verzerrt? Was hättest du dir an dieser Stelle gewünscht? Ein anonymisiertes Beispiel genügt. Teste eine geänderte Regel am Ausgangsfall und an der umgekehrten Variante, bevor du sie übernimmst.
