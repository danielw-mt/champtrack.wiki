This screen is for testing new widgets that should not be put on the Main Screen or Setting screen yet.

# Stopwatch

The stopwatch was implemented using this library. https://pub.dev/packages/stop_watch_timer
The reset button, +1 sec and -1 sec button use a workaround to work. Basically the time gets reset, the preset time gets cleared and a new preset time gets set.

# Action Tracker
A button that triggers an alert popup from [Rflutter alert](https://pub.dev/packages/rflutter_alert). The popup contains actions depending on the state of the game (attack or defense). Later this will be triggered from the main screen after a point is clicked on the field. 

# Player Selection Menu
A dialog just like the action tracker that pops up from a button. You can select all players that are currently on the field to assign them an action. Later this will be automatically triggered after selecting an action in the action tracker. 