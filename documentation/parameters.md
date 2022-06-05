## Action Parameters

Issue #24, Issue #93

|Parameter |Angriff / Abwehr  | Gewichtung|Variablenname in  `constants/game_actions.dart`|
--- | --- | ---|---|
|Tore Position|Angriff|5|`goalPos`|
|Tore in 9m|Angriff|4|`goalUnderNine`|
|Tore außerhalb 9m|Angriff|5|`goalOutsideNine`|
|Tore in letzten 5 min|Angriff|9|`goalLastFive`|
|Assists|Angriff|7|`assist`|
|1 vs 1 mit 7m|Angriff|7|`oneVsOne`|
|2 min ziehen|Angriff|9|`twoMin`|
|Fehlwurf Position|Angriff|-6|`errThrowPos`|
|Fehlwurf in 9m|Angriff|-8|`errThrowUnderNine`|
|Fehlwurf außerhalb 9m|Angriff|-6|`errThrowOutsideNine`|
|Fehlwurf in letzten 5 min |Angriff|-10|`errThrowLastFive`|
|TRF (technischer Fehler)|Angriff / Abwehr|-8|`trf`|
|Rote Karte|Abwehr(/Angriff)|-15|`redCard`|
|Foul mit 7m Folge|Abwehr|-7|`foulWithSeven`|
|Zeitstrafe|Abwehr|-8|`timePenalty`|
|Block ohne Ballgewinn|Abwehr|3|`blockNoBall`|
|Block mit Steal|Abwehr|8|`blockAndSteal`|
|Steal|Abwehr|TBD|
|*1vs1 verloren*|Abwehr|TBD|
|*Abpraller verlieren*|Abwehr|TBD|

*Parameters in italics may only be introduced as potential additional parameters but will not be part of the default Ef-Score computation*

## Position Parameters
TODO in the scope of issue #60

![Draft_1-13](uploads/61cb0c3b2ee3c68d8d992e9d8054644f/Draft_1-13.jpg)

## Begriff Glossar
Issue #64

| Begriff | Beschreibung|
--- | --- |
Tor | Player erziehlt regelkonform ein Tor |
Assist | Ein Player bereitet ein Tor mit einer unmittelbaren Aktion vor | 
Fehlwurf | Ein Player nimmt den Abschluss verwirft aber und bekommt auch kein Foul zugesprochen |
Foul | Ein Player begeht ein einfaches Foul (hier nicht Stürmerfould) |
2min ziehen | Ein Player zwingt mit einer Offensiv-Aktion die Abwehr zu einer Aktion welche mit einer 2min Strafe belegt wird |
2min Zeitstrafe | Ein Player wird nach einer Aktion vom Schiedsrichter mit einer 2min Zeitstrafe belegt |
7m ziehen | Ein Player zwingt die Abwehr mit einer 1vs1 Situation zu einer Aktion welche mit einem 7m bestraft wird |
7m Strafwurf | Nach einer Aktion wird auf einen 7m Strafwurf entschieden |
Gelbe Karte | Eine Aktion eines Players wird mit der gelben Karte bestraft |
Rote Karte | Sich häufende Zeitstrafen oder eine einzelne Aktion führen zu einer roten Karte |
Block | Ein Player blockt den Wurfversuch eines Gegners |
Block + Steal | Ein Block resultiert in einem direkten Ballgewinn für das Team |
Technischer Fehler | Ein Player begeht einen der folgenden Fehler: <br> <ul> <li>Stürmerfoul</li> <li>Tippfehler</li> <li>Schrittfehler</li> <li>Fehlpass</li> <li>Fangfehler</li> <li>Falsch ausgeführter Freiwurf/7m/Einwurf</li> <li>Übertritt</li> <li>Laufen durch den Kreis</li> <li>Ball übergeben</li> <li>Anlaufen aus dem Aus</li> </ul> |





