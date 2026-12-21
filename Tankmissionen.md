> **Vorschau auf v0.1.5-rc.1** · Die Webversion v0.1.4 bietet Frachtplanung. Der folgende Ablauf gilt für den vorbereiteten Stand mit der Schaltfläche **Tankmissionen**.

## Vor dem Start

Wähle **Tankmissionen** und unter **Tanker** das passende Schiff. **H₂** steht für Wasserstoff und **QT** für Quantumtreibstoff. Der Rechner bezieht sich auf die Verkaufspods. Den Treibstoff für deinen eigenen Antrieb kannst du bei den Kosten berücksichtigen.

1. **Pods kontrollieren.** Klappe **Treibstoffpods** auf. Vergleiche Namen, Sorten und Kapazitäten mit deinem Schiff. Die Ausgangsbelegung der Starfarer umfasst vier H₂-Pods und zwei QT-Pods zu je 16 SCU. Für die Gemini ist das eine anpassbare Annahme. Über **Eigene Konfiguration** und **+ Pod** kannst du ein anderes Profil abbilden.
2. **Vorrat eintragen.** Lies am Terminal ab, wie viel von jeder Sorte an Bord ist. **Alle Pods füllen** setzt im Rechner den Vorrat auf die eingetragene Kapazität. Die Schaltfläche führt keinen Einkauf im Spiel aus.
3. **Reserve wählen.** Die Reserve soll nach jeder Abgabe noch an Bord sein. Bei 64 SCU H₂ und 4 SCU Reserve kannst du zunächst 60 SCU verkaufen. Liegt schon der Startbestand einer Sorte unter der Reserve, plant der Rechner einen ersten Nachkauf ein.
4. **Aufträge anlegen.** Nutze je Schiff oder Flotte eine Zeile. Trage H₂ und QT in SCU ein. Mit **+ Auftrag** ergänzt du weitere Kunden, mit **Vorziehen** änderst du die Reihenfolge. Der Planer folgt dieser Reihenfolge.

## Eine Flotte mit der Starfarer versorgen

Wähle bei leerer Auftragsliste **+ Flottenbeispiel**. Bei bereits eingetragenen Kunden wird das Beispiel ergänzt. Prüfe, dass für den Vergleich nur **Critical Fleet Refuel** in der Liste steht.

![Vorschau der Tankplanung mit der Starfarer, dem Flottenbeispiel und beispielhaften Einkaufspreisen](https://raw.githubusercontent.com/wiki/Talaren/scu-laderaum-planer/bilder/Flottenplanung.png)

| Sorte | Voller Start | Bedarf | Reserve | Fehlmenge |
| --- | ---: | ---: | ---: | ---: |
| H₂ | 64 SCU | 67 SCU | 0 SCU | 3 SCU |
| QT | 32 SCU | 36 SCU | 0 SCU | 4 SCU |

Bei diesem Auftrag übersteigt der Bedarf in beiden Sorten die Kapazität. Der Planer zeigt **Teilabgabe erforderlich** und einen Tankstopp. Prüfe im Spiel, ob du den Auftrag unterbrechen kannst. Bei einer Flotte mit bekannten Einzelbestellungen ist eine Zeile pro Schiff genauer. Verteile dann die Gesamtvergütung auf die einzelnen Zeilen, sodass sie insgesamt nur einmal zählt.

## Tankstopps richtig lesen

- **Vorrat reicht für die Route** bedeutet, dass alle Kunden unter Einhaltung der Reserve versorgt werden können.
- **Vorher nachtanken** erscheint, wenn die nächste Bestellung nach einem vollständigen Nachkauf am Stück möglich ist.
- **Teilabgabe erforderlich** heißt, dass mindestens ein Auftrag selbst bei vollem Start zu groß ist. Die Rechnung setzt voraus, dass du zwischendurch nachkaufen darfst.
- **Mit dieser Belegung nicht möglich** kann beispielsweise erscheinen, wenn eine benötigte Sorte keinen verfügbaren Pod hat oder die gesamte Kapazität als Reserve gebunden ist.

Bei jedem Stopp füllt das Modell beide Sorten ganz auf. Im Flottenbeispiel sind dadurch am Ende wieder **61 SCU H₂ und 28 SCU QT** an Bord. Welche Station erreichbar ist und was sie verkauft, prüfst du im Spiel.

## Belegung ändern

Die **Pod-Empfehlung bei vollem Start** vergleicht mögliche Belegungen. **Übernehmen und voll starten** ändert im Browser die Sorten und setzt einen vollen Startbestand. Prüfe den tatsächlichen Bestand erneut, bevor du mit der Tour rechnest.

Der Browser merkt sich Pods, Vorrat und Reserve pro Profil. Preise und Aufträge bleiben beim Profilwechsel bestehen. **Podbelegung zurücksetzen** stellt die ursprünglichen Pods wieder her und lässt den eingegebenen Vorrat stehen. Prüfe ihn nach dem Zurücksetzen gegen die neue Kapazität.

---

[Anwenderhandbuch](https://github.com/Talaren/scu-laderaum-planer/wiki/Home) · [Nachkauf und Stundenverdienst](https://github.com/Talaren/scu-laderaum-planer/wiki/Ertrag) · [Planer im Flugdeck](https://github.com/Talaren/scu-laderaum-planer/wiki/Flugdeck) · [Fehlerhilfe](https://github.com/Talaren/scu-laderaum-planer/wiki/Fehlerhilfe)
