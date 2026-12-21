## Ich finde eine Funktion nicht

| Beobachtung | Lösung |
| --- | --- |
| Die Seite ist auf Englisch. | Oben unter **Language** die Option **Deutsch** wählen. |
| Tankmissionen, Railen oder aufklappbare Grids fehlen. | Prüfe unten die Version. Diese Neuerungen gehören zur Vorschau und fehlen in v0.1.4. |
| In der Anleitung steht „Ladung“, bei mir „Ladeflug“. | Die Vorschau verwendet neue Bezeichnungen. **Lieferung übernehmen** in v0.1.4 entspricht **Ganze Ladung als geliefert markieren**. |
| Die Offline-Seite zeigt kaum Inhalt oder keine Schiffe. | Entpacke das vollständige Standalone-Archiv in einen eigenen Ordner. Öffne danach die enthaltene `index.html`. Prüfe, ob JavaScript im Browser erlaubt ist. |
| Der Planer lässt sich im Flugdeck nicht öffnen. | Prüfe [Projektordner und Qt WebEngine](https://github.com/Talaren/scu-laderaum-planer/wiki/Flugdeck). Ein Unterordner zu viel oder eine alte Webversion verhindert die Einbettung. |

## Die Frachtberechnung ist blockiert

1. **Schiff prüfen.** Leere gegebenenfalls das Suchfeld und wähle ein Schiff aus der Liste.
2. **Zeilen prüfen.** Ergänze fehlende Mengen oder entferne ungenutzte Zeilen. Verwende ganze Zahlen. Die gelieferte Menge darf die Gesamtmenge nicht überschreiten.
3. **Kisten prüfen.** Vergleiche die [größte Missionskiste mit dem größten Platz](https://github.com/Talaren/scu-laderaum-planer/wiki/Kistengroessen). In v0.1.4 kann bereits ein zu hoch eingestelltes Kistenlimit die Berechnung blockieren. Bei einer tatsächlich zu großen Kiste brauchst du ein anderes Schiff.
4. **Umfang prüfen.** Teile viele Aufträge in Gruppen mit höchstens 15 offenen Zeilen auf. In der Vorschau gilt die Grenze auch dann, wenn mehrere Waren an dasselbe Ziel gehen.

## Die Restmenge stimmt nicht

- **Nach einem Stopp fehlen mehrere Lieferungen.** Der Knopf unter einem Flug verbucht alle Zeilen dieser Ladung. Korrigiere **Geliefert** pro Ziel und Ware. [Beispiel mit zwei Stopps](https://github.com/Talaren/scu-laderaum-planer/wiki/Ladeplan)
- **Zwei Waren für dieselbe Station werden getrennt gezählt.** v0.1.4 zählt offene Auftragszeilen. In der Vorschau muss der Zielname bei beiden Waren identisch geschrieben sein, damit ein gemeinsamer Stopp erscheint.
- **Eine neue Berechnung nennt eine andere Kistengröße.** Der Planer teilt die verbleibende Menge neu auf. Prüfe, welche Container tatsächlich an Bord sind.
- **Nach dem Neuladen erscheint ein alter Plan.** Prüfe, ob die Adresse einen älteren Abschnitt `#share=` enthält. Sichere neue Eingaben vor dem Neuladen über [Link kopieren](https://github.com/Talaren/scu-laderaum-planer/wiki/Plan-teilen).

## Die Tankprognose fehlt oder ergibt unerwartete Werte

Diese Prüfungen gelten für die Vorschau.

- Gib Podnamen eindeutig an und verwende für jede Kapazität einen Wert größer als null. Vorrat und Reserve dürfen die Kapazität der jeweiligen Sorte nicht überschreiten.
- Trage Mengen und Preise ohne Tausendertrennzeichen ein. Bei der Tankplanung sind Komma oder Punkt und bis zu drei Nachkommastellen zulässig. Verwende beispielsweise `124250` für 124.250 aUEC.
- Prüfe bei einem unerwarteten Tankstopp auch die Reserve der zweiten Sorte und die Reihenfolge der Kunden.
- Fehlt der Stundenwert, prüfe [Einkaufspreise, weitere Kosten und Gesamtdauer](https://github.com/Talaren/scu-laderaum-planer/wiki/Ertrag). Eine Auftragsvergütung von 0 und ein leeres Feld haben unterschiedliche Bedeutungen.

## Ein Problem melden

Für einen [Fehlerbericht auf GitHub](https://github.com/Talaren/scu-laderaum-planer/issues) helfen Version, Browser, Online- oder Offlinebetrieb, Schiff, Kistenlimit und ein kleines reproduzierbares Beispiel. Beschreibe auch, was du erwartet hast und was angezeigt wurde. Verwende anonymisierte Zielnamen oder Beispieldaten, wenn du einen Link oder ein Bildschirmfoto mitschickst.

---

[Anwenderhandbuch](https://github.com/Talaren/scu-laderaum-planer/wiki/Home) · [Online und offline starten](https://github.com/Talaren/scu-laderaum-planer/wiki/Schnellstart) · [Schiffe, Grids und Kisten](https://github.com/Talaren/scu-laderaum-planer/wiki/Kistengroessen) · [Tankmissionen planen](https://github.com/Talaren/scu-laderaum-planer/wiki/Tankmissionen)
