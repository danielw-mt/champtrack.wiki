### Tool
[**Figma**](https://www.figma.com/)
- easy to use, mobile app
- pricing: 3 free project (Starter -> NOT private)
- free for students after validation: (https://www.figma.com/de/education/)
- can test screens directly on the iPad[]
- collaborative -  up to 3 people can work on 1 project (free version)

--------------------------------------------------

### Brainstorming


|| | | |  |
| --- | --- | --- | --- | --- |
| **Angriff vs. Abwehr** | Gestensteuerung | Tab auf button | Beides gleichzeitig |  |
| **Spieler vs. Aktionen** | Ort → Aktion → Spieler | Spieler → Aktion → Ort | Aktion → Spieler → Ort | Aktion → Ort → Spieler |
| **Aktionen** | Pop up aller Aktionen | Assist gemeinsam mit Schützen auswählen | pop up mit kreisförmiger Anordnung |  |
| **Spieler** | Pop up der aktuellen Spieler | alle Spieler anzeigen; aktive hervorheben  | konstant sichtbar z.B. Leiste | Spieler auf Position und mit Stats |
| **Auswechslung** | button → pop-up → ohne position | position mit eingeben |  |  |
| **Fehler** | button, swipe → nur letzte Aktion löschen | über Zeitleiste, Aktion auswählen und Aktion (verbraucht viel Platz) |  |  |
| **Zeit** | button (kritische Phase) → roter Rand (vergessen? logging, letzten 20 Aktionen nehmen) | tracken (grob): - Halbzeit - Auszeit  - kritische Phase (erleichtert Langzeitstatistiken und kann mit logging gematcht werden | aus Datei, Zeiten exportieren und mit logging matchen |  |
| **Score** | nicht anzeigen, da es in der Halle angezeigt wird | exportieren aus Datei |  |  |
| **hoch vs quer** | bedienung? |  |  |  |
| **Ef Score** | Leiste am Rand | Color coding  |  |  |
| **Torwart** | gemeinsam mit allen Spielern | Aktionen gemeinsam auflisten | Torwart separates pop up |  |
| **Stats** | Tap button → button to return to game in same place (Vincent) |  |  |  |
| **Undo** | button → letzte Eingabe wird gelöscht |  |  |  |
| **Zeitstrafen** | andere Gewichtung bei Unterzahl? Prio low  | über Bericht aus Internet syncen für Gegner?! → für performance über Saison |  |  |
| **Menü** | Spiel/ Mannschaft/ Saison anlegen |  |  |  |

**Spieler vs Aktion**
- Vergessen
- Bedienbarkeit

**Screens**
- Spieleingabe
- Hauptmenü
- Statistik
- Spiel anlegen
- (Training)

**kritische Zeit**
- sind die letzten 5 min
- gibt es in jedem Spiel eine kritische Phase?
- mit Logging verbinden?

**Export**
- Zeit: Halbzeit, Auszeit, kritische Phase
- Score
- 2 min (aber nur ob Heim oder Gast)
- 7 min (geworfen + verworfen)
- (gelbe Karten)

→ wie können wir von der NuLiga Seite gut Infos exportieren?

---------------------------------------------------
### First Design Choices
- **Format**: Querformat
- **Position**: Halbfeld anstatt gesamtes Spielfeld anzeigen

![image](uploads/dc49925c525f85d918f0a974f9a7a312/image.png)
- **Reihenfolge Anzeige**: Ort-> Aktion -> Spieler
- **Anzeige**: Fixierte, zentrale Pop-Ups als Grid (1. Sprint) 
- **Spieler**: Trikot, Nummer & Name Kombination darstellen 

![image](uploads/9e4e7e3e358f44b81c791b62fd874337/image.png)
- **Auswechslung**: Wechsel über Ef-Score Pop-Ups einleiten mit Erweiterungsmöglichkeit für außer Positionspielerwechsel (in dieser Ansicht wird gleichzeitig auch der score der potentiellen Wechselspieler angezeigt)

![image](uploads/b5b58b9ad2846d54f5ff7d101496e6aa/image.png)
- **Undo**: 
     - Reversebutton (1. Sprint)
     - Aktions Feed (2. Sprint)
- **Zeit**: 
     - Start/Stop Button (1. Sprint)
     - +/- 1 Sec Korrekturbutton (2. Sprint)
     - Letzten 5min manuell über Button tracken (bessere Lösung steht noch aus)

### Discuss:
- color palette
- Assist Exit Button 
- Ef Score Anzeige
   - rechts anzeigen -> schneller mit Hand auswählen
   - gut scannbar 
   - kann spieler mehr oder weniger an Kreis anordnen (Mitte = Kreis, Rückraummitte)
   - mehr Platz für Spielfeld -> Spielfeld zeigen aus der Richtung von Bank! (WICHTIG)
   - eine Farbe mit verschiedenen Saturierungen

- Spieler Darstellung ist noch nicht generisch