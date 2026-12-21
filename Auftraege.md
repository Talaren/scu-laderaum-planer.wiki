Plane jeweils die Aufträge, die du **am selben Ort abholst**. Wenn ein zweiter Abholort hinzukommt, sichere zuerst deinen bisherigen [Frachtlink](https://github.com/Talaren/scu-laderaum-planer/wiki/Plan-teilen) und lege dann einen eigenen Plan dafür an.

## Schiff und Abholung

| Eingabe | Bedeutung |
| --- | --- |
| **Schiff finden** | Filtert die Schiffsliste. Prüfe danach die Auswahl unter **Schiff** und die Variante. |
| **Abholung** | Gemeinsamer Startort aller Zeilen, etwa Baijini Point. |
| **Standardfracht** | Ware für alle Zeilen mit leerem Feld **Fracht**. Für gemischte Waren darfst du hier auch ganz auf eine Vorgabe verzichten. |

## Eine Zeile pro Lieferung

Klicke für jede weitere Lieferung auf **Ziel hinzufügen**. Gib unterschiedliche Waren auch dann getrennt ein, wenn sie an denselben Ort gehen.

| Ziel | Fracht | Menge (SCU) | Geliefert | Offen |
| --- | --- | ---: | ---: | ---: |
| Everus Harbor | Quartz | 48 | 16 | 32 |
| Everus Harbor | Corundum | 8 | 0 | 8 |
| Seraphim Station | Quartz | 32 | 0 | 32 |

Hier sind **72 SCU** offen. Davon gehören 40 SCU nach Everus Harbor. Die 16 bereits gelieferten SCU bleiben in der ursprünglichen Gesamtmenge von 48 SCU enthalten. Würdest du stattdessen die Menge auf 32 verkleinern und 16 als geliefert stehen lassen, zöge der Planer dieselbe Lieferung doppelt ab.

- **Menge (SCU)** ist der gesamte Auftrag dieser Zeile. Verwende ganze SCU. In der Vorschau sind 1 bis 100.000 SCU pro Zeile möglich.
- **Geliefert** ist die Summe aller bisherigen Abgaben dieser Zeile. Sie darf höchstens so groß wie die Gesamtmenge sein.
- **Offen** ergibt sich aus der Differenz. Bei null ist die Zeile erledigt.

Verwende für denselben Ort dieselbe Schreibweise. In der Vorschau zählt der Planer die Orte getrennt von den Auftragszeilen. Erst wenn auch die zweite Ware für Everus Harbor ausgeliefert ist, gilt dieser Stopp als erledigt. v0.1.4 zählt bei **Aktive Ziele** die offenen Zeilen.

## Kistenlimit und Berechnung

Wähle die größte Missionskiste, die der Auftrag beziehungsweise der Aufzug für diese Tour vorsieht. Ein Limit gilt für alle Zeilen des Plans. Bei verschiedenen Vorgaben solltest du die Aufträge getrennt prüfen. Informationen zu vorgegebenen Kisten findest du unter [Schiffe, Grids und Kisten](https://github.com/Talaren/scu-laderaum-planer/wiki/Kistengroessen).

**Berechnen** aktualisiert die Lieferübersicht. Für große Pläne kann in der Vorschau kurz „Berechne Flugplan …“ erscheinen. Berücksichtige bei der Planung höchstens 15 offene Auftragszeilen gleichzeitig.

## Aufräumen

- **Entfernen** löscht die betreffende Zielzeile aus dem Entwurf.
- **Abholung leeren** löscht den Abholort und die Standardfracht. Kontrolliere danach Zeilen ohne eigene Warenangabe.
- **Ziele leeren** ersetzt die Lieferliste durch eine leere Zeile. Sichere den Plan vorher, wenn du ihn noch brauchst.

---

[Anwenderhandbuch](https://github.com/Talaren/scu-laderaum-planer/wiki/Home) · [Ladeplan und Teillieferungen](https://github.com/Talaren/scu-laderaum-planer/wiki/Ladeplan) · [Schiffe, Grids und Kisten](https://github.com/Talaren/scu-laderaum-planer/wiki/Kistengroessen)
