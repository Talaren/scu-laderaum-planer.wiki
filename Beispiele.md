Unter **Szenarien** wählst du ein Beispiel und klickst auf **Beispiel laden**. Dadurch werden die bisherigen Frachteingaben ersetzt. Sichere deinen eigenen Plan vorher über [Link kopieren](https://github.com/Talaren/scu-laderaum-planer/wiki/Plan-teilen).

## RAFT mit drei kleinen Zielen und einem großen Auftrag

Wähle **RAFT: drei kleine Ziele, ein Vollflug**. Du holst 288 SCU Quartz auf MIC-L1 ab. Bei 16 SCU pro Kiste ergibt sich folgende Aufteilung.

| Ladeflug | Empfänger | SCU | 16er-Kisten |
| --- | --- | ---: | ---: |
| 1 | Pyro Gateway | 176 | 11 |
| 2 | Seraphim Station | 48 | 3 |
| 2 | Baijini Point | 32 | 2 |
| 2 | Everus Harbor | 32 | 2 |
| **Gesamt** | **4 Stopps** | **288** | **18** |

Obwohl der erste Flug im Beispiel „Vollflug“ heißt, bleiben von 192 SCU noch 16 SCU frei. Keiner der anderen drei Aufträge passt vollständig in diesen Rest. Die kleinen Aufträge fliegst du mit einer zweiten Ladung von 112 SCU.

## RAFT mit 1.723 SCU Processed Food

Wähle **Ein Ziel, große Menge**. Bei einem Limit von 16 SCU zeigt der Planer **neun Ladeflüge**. Acht volle Ladungen zu je 192 SCU ergeben 1.536 SCU. Für den letzten Flug bleiben 187 SCU.

| Größe | Kisten im letzten Flug | SCU |
| --- | ---: | ---: |
| 16 SCU | 11 | 176 |
| 8 SCU | 1 | 8 |
| 2 SCU | 1 | 2 |
| 1 SCU | 1 | 1 |
| **Gesamt** | **14** | **187** |

Bestätige die Ladung jeweils erst nach dem Entladen. Wenn du bereits vor dem Planen zwei volle Flüge erledigt hast, trage bei **Geliefert** 384 ein und lasse die ursprüngliche Menge bei 1723.

## Weitere Szenarien in v0.1.4

- **Eine Fracht, mehrere Ziele** zeigt, wie sich mehrere Empfänger eine Ladung teilen können.
- **Gemischte Fracht, teils gleiches Ziel** zeigt, warum du beim Einladen nach Ware und beim Ausladen nach Ziel sortierst.
- **Schiff zu klein für Missionskiste** zeigt eine unpassende 16er-Kiste auf einer Avenger Titan. Die [Kistenprüfung](https://github.com/Talaren/scu-laderaum-planer/wiki/Kistengroessen) erklärt den Unterschied zwischen Gesamtvolumen und Einzelkiste.

## Vorschau mit der Railen

Lade **Railen · 285 SCU an vier Ziele**. Hier teilen sich 270 SCU Quartz und 15 SCU Corundum sechs Frachtgrids. Ändere zum Vergleich **Max. Missionskiste** von 16 auf 32 SCU.

| Limit | Ladungen | Kisten | Be- und Entladevorgänge |
| --- | ---: | ---: | ---: |
| 16 SCU | 1 | 23 | 46 |
| 32 SCU | 1 | 15 | 30 |

Mit den größeren Kisten sparst du im Modell **16 Handgriffe**. Jede Kiste wird einmal ein- und einmal ausgeladen. Der Vergleich setzt voraus, dass der Aufzug diese Kisten tatsächlich ausgibt und dein Schiff sie aufnehmen kann.

---

[Anwenderhandbuch](https://github.com/Talaren/scu-laderaum-planer/wiki/Home) · [Schiffe, Grids und Kisten](https://github.com/Talaren/scu-laderaum-planer/wiki/Kistengroessen) · [Ladeplan und Teillieferungen](https://github.com/Talaren/scu-laderaum-planer/wiki/Ladeplan)
