## Was bedeuten SCU, Grid und Slot?

| Begriff | Bedeutung im Planer |
| --- | --- |
| **SCU** | Volumeneinheit für die Ware und die Größe eines Containers. 32 SCU Ware können eine 32er-Kiste oder zwei 16er-Kisten sein. |
| **Frachtgrid** | Eine zusammenhängende Ladefläche des Schiffs. Ein Schiff kann mehrere getrennte Flächen besitzen. |
| **Slot** | Ein rechnerischer Platz auf einem Grid. Ein Platz für 32 SCU kann im Modell auch mehrere kleinere Kisten aufnehmen. |
| **Max. Missionskiste** | Obergrenze für die Kisten, die der Planer pro Auftragszeile aus der offenen Menge bildet. |

Die Argo RAFT ist mit sechs 32er-Plätzen hinterlegt. Das ergibt 192 SCU. Bei einem Kistenlimit von 16 SCU kannst du rechnerisch bis zu zwölf 16er-Kisten laden.

## Passt die Kiste wirklich?

1. Prüfe das Schiff und die Variante. Achte auf Zusatzmodule und Hinweise unter **Schiff & Grid**.
2. Wähle **Max. Missionskiste** passend zum Auftrag und Aufzug. Die verfügbaren Größen sind 1, 2, 4, 8, 16, 24 und 32 SCU. **Keine Begrenzung** lässt die Standardgrößen bis 32 SCU zu.
3. Vergleiche die errechneten Kisten mit den tatsächlich ausgegebenen Containern. Der Planer bildet je Lieferung zuerst die größtmöglichen Kisten. Bei 27 SCU und einem Limit von 16 SCU ergeben sich 16 + 8 + 2 + 1 SCU.
4. Eine Kiste muss auf **einen** geeigneten Platz passen. Mehrere kleine Flächen lösen das Problem einer zu großen, fest vorgegebenen Missionskiste nicht. Auch ein zweiter Flug hilft dann nicht.

## Warum blockiert die Avenger Titan bei nur 4 SCU?

Die Titan nimmt im Modell höchstens 4 SCU pro Kiste auf. Bei einem eingestellten Limit von 32 SCU verhalten sich die Versionen unterschiedlich.

| Eingabe | v0.1.4 | Vorschau |
| --- | --- | --- |
| 4 SCU Ware, Limit 32 | Prüft das Limit und blockiert | Plant eine passende 4er-Kiste |
| 16 SCU Ware, Limit 16 | Blockiert | Blockiert wegen einer 16er-Kiste |

Wenn du bei v0.1.4 sicher weißt, dass der Auftrag nur eine 4er-Kiste enthält, kannst du für diesen Fall mit 4 SCU rechnen. Prüfe zuvor die anderen Auftragszeilen. Ein kleineres Limit verändert auch deren berechnete Kisten. Im Spiel werden bestehende Missionscontainer dadurch nicht geteilt.

![Vorschau der Meldung mit der geplanten 16er-Kiste und dem 4er-Limit der Titan](https://raw.githubusercontent.com/wiki/Talaren/scu-laderaum-planer/bilder/Blockiert.png)

## Vorschau mit aufklappbaren Grids

Klicke unter **Schiff & Grid** auf die Zeile mit der Kapazität. Du siehst bei hinterlegten Daten den Namen, das Volumen, die Zellmaße und die Platzaufteilung jeder Fläche. Das funktioniert bereits vor Eingabe eines Auftrags.

![Vorschau der sechs Ladeflächen der Gatac Railen](https://raw.githubusercontent.com/wiki/Talaren/scu-laderaum-planer/bilder/Railen.png)

Die Vorschau enthält 83 Schiffsprofile. Das Modell verwendet eine feste Aufteilung pro Grid. Es prüft weder die tatsächliche Belegung noch den Weg durch Luken oder dreidimensionale Kollisionen. Für die Railen rechnet der Planer mit 32er-Plätzen. Die Quellen zur maximalen Kistengröße weichen voneinander ab. Prüfe sie bei Bedarf in `Frachtgrids.md` im zugehörigen Paket und vergleiche die Annahmen mit deiner Spielversion.

---

[Anwenderhandbuch](https://github.com/Talaren/scu-laderaum-planer/wiki/Home) · [Beispiele für RAFT und Railen](https://github.com/Talaren/scu-laderaum-planer/wiki/Beispiele) · [Fehlerhilfe](https://github.com/Talaren/scu-laderaum-planer/wiki/Fehlerhilfe)
