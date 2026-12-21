## Einmal laden, zweimal ausliefern

Im [RAFT-Beispiel](https://github.com/Talaren/scu-laderaum-planer/wiki/Schnellstart) zeigen **1 Ladeflug** und **2 aktive Ziele** denselben Auftrag aus zwei Blickwinkeln. Du belädst das Schiff einmal und fliegst danach zwei Empfänger an. In der Vorschau heißen die Kennzahlen **Ladungen** und **Offene Stopps**.

![Ladeflug 1 der RAFT mit der Aufteilung auf Everus Harbor und Seraphim Station in v0.1.4](https://raw.githubusercontent.com/wiki/Talaren/scu-laderaum-planer/bilder/Ladeflug.png)

### Bei der Abholung

1. Lies **Einladen nach Fracht**. Für diesen Flug holst du vier 16-SCU-Kisten Quartz aus dem Aufzug.
2. Prüfe **Ausladen nach Ziel**. Lege zwei Kisten für Everus Harbor und zwei für Seraphim Station so ab, dass du sie getrennt entnehmen kannst.
3. Klappe **Slot-Belegung** auf, wenn du den Vorschlag für die einzelnen Ladeplätze sehen möchtest. In der Vorschau siehst du bei bekannten Grids auch die geplante Menge je Ladefläche.

Die **gesamte Ladung** in der Übersicht kann mehrere Flüge umfassen. Hole bei einem Großauftrag zunächst nur die Kisten für den ausgewählten Flug. Der Planer berechnet die Beladung. Du entscheidest, in welcher Reihenfolge du die Ziele anfliegst.

### Nach dem ersten Stopp

Du hast in Everus Harbor zwei 16er-Kisten abgegeben. Gehe in der Eingabe zur Zeile **Everus Harbor** und setze **Geliefert** auf **32**. Lasse die ursprüngliche **Menge (SCU)** bei 32. In der Zeile für Seraphim Station bleibt **Geliefert** bei 0.

![Nach dem ersten Stopp bleibt auf der RAFT eine Lieferung mit 32 SCU offen, v0.1.4](https://raw.githubusercontent.com/wiki/Talaren/scu-laderaum-planer/bilder/Teillieferung.png)

Jetzt sind noch **32 SCU** offen. Der neu berechnete Plan kennt die Restaufträge. Er weiß nicht, ob die zwei verbleibenden Kisten noch an Bord liegen. Du musst sie in diesem Beispiel kein zweites Mal abholen.

### Wenn du nur einen Teil abgibst

Bei einer Lieferung von 48 SCU hast du zuerst 16 und später weitere 16 abgeliefert. Im Feld **Geliefert** steht nun **32**. So bleiben 16 offen. Prüfe die Neuberechnung gegen die noch vorhandenen Kisten, denn die Aufteilung aus der Restmenge kann sich ändern.

### Wenn die ganze Ladung erledigt ist

| Version | Schaltfläche unter dem betreffenden Flug |
| --- | --- |
| v0.1.4 | **Lieferung übernehmen** |
| Vorschau | **Ganze Ladung als geliefert markieren** |

**Beide Schaltflächen verbuchen alle Lieferungen des angezeigten Flugs auf einmal.** Verwende sie erst, wenn alle dort aufgeführten Abgaben erledigt sind. Bei einem Großauftrag zählt nur der Anteil dieser Ladung.

Zu früh geklickt? Korrigiere in den betroffenen Zielzeilen **Geliefert** auf den jeweils tatsächlich erreichten Gesamtstand. Klicke **Berechnen** und kontrolliere die Restmengen. Der Browserplaner verändert deinen Auftrag im Spiel nicht.

---

[Anwenderhandbuch](https://github.com/Talaren/scu-laderaum-planer/wiki/Home) · [Pläne speichern und teilen](https://github.com/Talaren/scu-laderaum-planer/wiki/Plan-teilen) · [Beispiele für RAFT und Railen](https://github.com/Talaren/scu-laderaum-planer/wiki/Beispiele) · [Fehlerhilfe](https://github.com/Talaren/scu-laderaum-planer/wiki/Fehlerhilfe)
