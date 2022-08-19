# Stopwatch Functionality

The stopwatch was implemented using this library. https://pub.dev/packages/stop_watch_timer
The reset button, +1 sec and -1 sec button use a workaround to work. Basically the time gets reset, the preset time gets cleared and a new preset time gets set.

A StopWatchTimer object is stored in the persistentController and the changeTime method is used to adapt this object to the newest time. When the + or - buttons are pressed this function is called to adapt the stored time by +1000 ms or -1000 ms respectively. 



The functions setMinutes and setSeconds are used to set a new time from the stopwatch popup.

# Popup when clicking on Stopwatch (Issue #319)
![Bildschirmfoto_von_2022-07-15_10-30-23](uploads/d8c98da1338ca58f9c4b7b9473204ea8/Bildschirmfoto_von_2022-07-15_10-30-23.png)    
The Container which displays the time using a *StreamBuilder* was changed to a *TextButton*. On pressing it, the function *callStopWatch()* is called. A dialog opens which is similar to the dialog opening when clicking on the score. The difference is, that here the Stopwatch of the current game is accessed through the PersistentController and the functions of the *StopwatchTimer* widget are used (see [Flutter Doku](https://pub.dev/packages/stop_watch_timer)).