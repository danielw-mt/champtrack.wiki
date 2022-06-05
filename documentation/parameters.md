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

*Parameters in italics may only introduced as potential additional parameters but will not be part of the default Ef-Score computation*

## Position Parameters
TODO in scope of issue #60

![Draft_1-13](uploads/61cb0c3b2ee3c68d8d992e9d8054644f/Draft_1-13.jpg)