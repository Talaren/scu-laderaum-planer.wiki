> **Vorschau auf v0.1.5-rc.1** · Die Ertragsprognose gehört zu den [Tankmissionen](https://github.com/Talaren/scu-laderaum-planer/wiki/Tankmissionen).

Wie viel bringt ein Auftrag, wenn du am Ende wieder so viel Treibstoff an Bord haben möchtest wie zu Beginn? Der Rechner zieht von den Einnahmen den Ersatz der abgegebenen Mengen und deine weiteren Kosten ab.

## Zahlungen richtig eintragen

| Wenn … | Dann … |
| --- | --- |
| ein Kunde pro SCU bezahlt | Lasse **Gesamtvergütung in aUEC** leer. Der Rechner verwendet die Felder **Verkauf je SCU** für H₂ und QT. |
| du den gesamten Erlös kennst | Trage alle Zahlungen einschließlich möglicher Prämien als **Gesamtvergütung** ein. Dieser Wert ersetzt für die Zeile den Erlös nach SCU-Preis. |
| du nur eine zusätzliche Prämie kennst | Addiere sie zum erwarteten Treibstofferlös und trage die Summe ein. Die Prämie allein wäre als Gesamtvergütung zu niedrig. |
| mehrere Zeilen zu einer Flotte gehören | Verteile die Vergütung auf die Zeilen. Eine leere Zeile bei der Vergütung nutzt den SCU-Preis. Eine eingegebene **0** bedeutet null aUEC. |

Gib unter **Preise und Dauer** die Einkaufspreise der benötigten Sorten ein. **Weitere Kosten in aUEC** können etwa deinen eigenen Treibstoffverbrauch enthalten. Verwende 0, wenn keine weiteren Kosten anfallen. Trage die gesamte Zeit einschließlich Anflug, Wartezeiten, Andocken, Nachkauf und Rückkehr in Minuten ein.

## Beispiel mit 90 Minuten Gesamtdauer

Verwende das [Flottenbeispiel der Starfarer](https://github.com/Talaren/scu-laderaum-planer/wiki/Tankmissionen) mit 67 SCU H₂ und 36 SCU QT. Die folgenden Einkaufspreise und Zusatzkosten sind frei gewählte Beispielwerte.

| Rechnung | Ergebnis |
| --- | ---: |
| Gesamtvergütung | 124.250 aUEC |
| Wasserstoff · 67 × 600 | 40.200 aUEC |
| Quantum · 36 × 1.200 | 43.200 aUEC |
| Nachkauf für beide Sorten | 83.400 aUEC |
| Weitere Kosten | 1.850 aUEC |
| **Überschuss** · 124.250 − 83.400 − 1.850 | **39.000 aUEC** |
| **Pro Stunde** · 39.000 × 60 ÷ 90 | **26.000 aUEC/h** |

![Vorschau der Ertragsprognose mit einem Tankstopp und 26.000 aUEC pro Stunde](https://raw.githubusercontent.com/wiki/Talaren/scu-laderaum-planer/bilder/Ertrag.png)

## Warum ist der Nachkauf größer als der Tankstopp?

Unterwegs füllst du im Beispiel 64 SCU H₂ und 32 SCU QT auf. Am Ende fehlen gegenüber dem vollen Start erneut 3 und 4 SCU. Zusammen hast du damit 67 und 36 SCU ersetzt. Diese Mengen stecken bereits im **Nachkauf**. Setze sie kein zweites Mal unter **Weitere Kosten** an.

Ein Strich bei **Nachkauf** kann auf einen fehlenden Einkaufspreis hinweisen. Für **Überschuss** müssen außerdem die weiteren Kosten bekannt und die Beladung möglich sein. **Pro Stunde** benötigt eine positive Dauer. Für eine Auswertung mit den tatsächlich im Spiel geflossenen Zahlungen verwende das [Bordbuch im Flugdeck](https://github.com/Talaren/Flugdeck/wiki/Bordbuch).

---

[Anwenderhandbuch](https://github.com/Talaren/scu-laderaum-planer/wiki/Home) · [Tankmissionen planen](https://github.com/Talaren/scu-laderaum-planer/wiki/Tankmissionen) · [Planer im Flugdeck](https://github.com/Talaren/scu-laderaum-planer/wiki/Flugdeck)
