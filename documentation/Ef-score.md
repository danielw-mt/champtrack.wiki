## Ef-Score Player

Issue #24

Diese Seite formuliert den Ef-Score in Worten aus, wie er im file "statistik_U19_21_22.numbers" ab Zeile 37 genutzt wird.


Ef-Score  
= (((Tore Position * 5)    
\+ (Tore in 9m * 4)   
\+ (Tore außerhalb 9m * 5)   
\+ (Tore in letzten 5min * 9)  
\+ (Assists * 7)  
\+ (1vs1 mit 7m * 7)  
\+ (Block ohne Ballgewinn * 3)  
\+ (Block mit Steal * 8)  
\+ (2min ziehen * 9))  

\- ((Fehlwurf Pos. * 6)  
\+ (Fehlwurf in 9m * 8)  
\+ (Fehlwurf außerhalb 9m * 6)  
\+ (Fehlwurf in letzten 5min * 10)  
\+ (TRFs * 8)  
\+ (Foul mit 7m folge * 7)  
\+ (Zeitstrafen * 8)))  

\/ (Tore Position +  Tore in 9m + Tore außerhalb 9m + Tore in letzten 5min + Assists + 1vs1 mit 7m + Block ohne Ballgewinn + Block mit Steal + 2min ziehen + Fehlwurf Pos. + Fehlwurf in 9m + Fehlwurf außerhalb 9m + Fehlwurf in letzten 5min + TRFs + Foul mit 7m folge + Zeitstrafen)


Die Unterteilung in Blöcke ist ausschließlich zur besseren Lesbarkeit.

## Ef-Score Torwart

Issue #177

Ef-Score  
= ((Paraden_Gesamt \* 100) / (Paraden_Gesamt + Gegentore))  
\+ ((Paraden_Außen + Paraden_Sonstige) * 2)  
\+ (Assists * 1,5)  
\+ (Tor * 1,5)    
\- (Fehlpässe * 2)  
\- (Fehlwurf * 2)  


