![class_diagram_draft.drawio.svg](uploads/32b4897c97aea6758586491be0a2129a/class_diagram_draft.drawio.svg)

# Detailed Description
## Ef-Score Calculation
- Issue #47
### Class `EfScore`
- This class holds the _Ef-Score_ of a Player instance in it's `score`-property
- Additionally, it stores the amount of actions of each type in a map called `actionStats`, and, to enable faster updates, the overall sum of actions in a separate variable `numOfActions`
- It also implements the calcluation of the _Ef-Score_ based on the parameters explained above in the function `calculate`
### Class `LiveEfScore`
- This class is used to track the realtime _Ef-Score_ of a player during a game.
- It class includes the function `addAction`, that needs to be called every time a new action is added to a `Player` object. It automatically updates the `score` property to the current _Ef-Score_ based on all actions the player has performed during the current game
- Analogously, the `revertAction` function needs to be called every time an action is removed (in case of accidentally wrong user input) and automatically updates the _Ef-Score_ accordingly