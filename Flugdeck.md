> **Vorschau auf v0.1.5-rc.1** · Anleitung für Flugdeck v1.8.4 unter Linux. Für die Einbettung brauchst du einen kompatiblen lokalen Planer. Die Webversion v0.1.4 hat diese Schnittstelle noch nicht.

## Den lokalen Planer verbinden

Lege die Ordner `Flugdeck` und `scu-laderaum-planer` nebeneinander ab. Der Planerordner enthält direkt `index.html`, `data/ship-catalog.js` und die zugehörigen Skripte und Übersetzungen. Wenn dein entpacktes Archiv einen anderen Ordnernamen hat, kannst du den absoluten Pfad beim Start angeben.

```bash
cd Flugdeck
FLUGDECK_PLANER="/pfad/zum/scu-laderaum-planer" ./anzeige
```

Ersetze den Beispielpfad durch deinen Ordner. Flugdeck benötigt zusätzlich PySide6 mit Qt WebEngine. Drücke auf der Startseite des Flugdecks **P**, um die Einbindung ohne Spiel zu prüfen. Weitere Hinweise enthält die [Installationsanleitung des Flugdecks](https://github.com/Talaren/Flugdeck/wiki/Installation).

## Einen Frachtplan übernehmen

1. Verfolge den gewünschten Auftrag im Spiel und öffne **Fracht → Laderaumplaner**. Ein bekanntes HUD-Ziel kann bereits eingetragen sein. Ergänze Abholung, weitere Ziele und Kistenlimit.
2. Prüfe das Schiff. Eigene Grids aus dem [Schiffsprofil](https://github.com/Talaren/Flugdeck/wiki/Schiffsprofile) ersetzen die Standardgrids.
3. Alternativ kannst du einen kompatiblen Frachtlink der Website kopieren und über **Link einfügen** laden.
4. Klicke **Plan übernehmen**. Kontrolliere anschließend in der [Frachtansicht](https://github.com/Talaren/Flugdeck/wiki/Fracht) die Empfänger und Sollmengen.

**Ganze Ladung als geliefert markieren** trägt die Abgaben dieser Ladung im Entwurf ein. Mit **Plan übernehmen** übergibst du den aktuellen Entwurf an das Flugdeck. **Schließen** verwirft unbestätigte Änderungen.

Bei fehlender oder falsch geschätzter Lieferung nutze **Eintragen** oder **Korrigieren** in der passenden Zeile. Öffne den Planer erneut, um die Restladung neu zu berechnen.

## Eine Tanktour übernehmen

Wähle unter **Profil → Verkaufstanks** die Podbelegung und Verkaufspreise. Gleiche in der Tankeransicht beide Bestände mit dem Terminal ab. Öffne **Tanker → Tankplan** oder drücke dort **P**. Die eingebettete Ansicht verwendet diese Vorgaben des Flugdecks.

Ergänze Kunden, Reserven, Einkaufspreise und Dauer. **Plan übernehmen** startet den Sollvergleich. Bei offenen Abgaben oder einem zwischenzeitlichen Schiffswechsel prüfe den Bestand und öffne den Plan erneut. [Tankeransicht im Flugdeck](https://github.com/Talaren/Flugdeck/wiki/Tanker)

## Was bleibt gespeichert?

Der normale Browser und das eingebettete Fenster teilen keinen Entwurfsspeicher. **Weblink kopieren** ist für kompatible Standardprofile verfügbar. Eigene Grids oder neuere Schiffe können in der Webversion fehlen. Vergleiche bei unterschiedlichen Versionen die Kistenaufteilung.

Für eine spätere Auswertung wähle im Flugdeck **Aufnahme starten**. Auch ein bereits übernommener Plan wird zu Beginn der Aufnahme berücksichtigt. Bestätigte Änderungen bleiben im [Flugarchiv](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv) nachvollziehbar.

---

[Anwenderhandbuch](https://github.com/Talaren/scu-laderaum-planer/wiki/Home) · [Pläne speichern und teilen](https://github.com/Talaren/scu-laderaum-planer/wiki/Plan-teilen) · [Fehlerhilfe](https://github.com/Talaren/scu-laderaum-planer/wiki/Fehlerhilfe)
