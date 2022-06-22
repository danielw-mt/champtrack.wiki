![class_diagram_draft.drawio.svg](uploads/ddff949f9feb6ba4a156254f0f6ddf9f/class_diagram_draft.drawio.svg)

# Detailed Description
## Gamestate and Database
When the app is started `utils/initializeLocalData.dart` updates the variables with their respective values from the database so that all models are stored locally and don't have to be fetched every time from the database. GlobalController stores these objects so that every Flutter widget can access them throughout the app. The app only syncs the gameState with firebase on specific occasions like when a game is finished.

## Teams and Players
After the startup and during the entire lifecycle of the app teams and players are stored within the cachedTeamsList variable in globalController. Inside all the teams corresponding to the club the user is currently logged in with are stored. Inside each team object all the respective players can be found. When a player, team or their properties are modified the respective object inside cachedTeamsList should be updated. The selectedTeam variable is a temporary variable that gets updated every time a new team is selected inside the setting screen.



## Ef-Score Calculation
- Issue #47
### Class `EfScore`
- This class holds the _Ef-Score_ of a Player instance in it's `score`-property
- Additionally, it stores the amount of actions of each type in a map called `actionStats`, and, to enable faster updates, the overall sum of actions in a separate variable `numOfActions`
- It also implements the calcluation of the _Ef-Score_ based on the parameters explained above in the function `calculate`
### Class `LiveEfScore`
- This class is used to track the realtime _Ef-Score_ of a player during a game.
- It class includes the function `addAction`, that needs to be called every time a new action is added to a `Player` object. It automatically updates the `score` property to the current _Ef-Score_ based on all actions the player has performed during the current game
- Analogously, the `removeAction` function needs to be called every time an action is removed (in case of accidentally wrong user input) and automatically updates the _Ef-Score_ accordingly
### Ef-Score update after `GameAction` was entered
- For this purpose, the setter method `updatePlayerEfScore()` in `controllers/tempController.dart` should be used
- it automatically updates the correct instance of a player based on its ID and updates the Ef-Score displaying widgets