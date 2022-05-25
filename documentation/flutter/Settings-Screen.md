# Selecting players
Players can be chosen from the players in firebase via dropdown and added using the plus button. 7 players from these selected players can be chosen to start on the field with the checkboxes. If less than 7 players are chosen a warning is generated and the game can not be started

# Starting and Stopping the game
The start and stop button create a game in firebase. When a game is started the id of the new game object that was saved to firebase is stored in the `currentGameId` variable in the game state so that this game object can be modified later on by other database calls. It is only possible to start a game once 7 players have been selected. The start and stop button also start or stop the ingame timer. The player list in the game object in the db is updated when the game is stopped because it may be possible that players that were not initially chosen have been added during the game.

![grafik](uploads/c4476781c3c4715b1d77273ff9df1b4e/grafik.png)


# Goal Switch
Using the goal switch swaps the sides of the goal of the user. By default it is to the right. Changing this switch will influence what actions pop up in the action menu.