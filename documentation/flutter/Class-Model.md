![class_diagram_draft.drawio.svg](uploads/32b4897c97aea6758586491be0a2129a/class_diagram_draft.drawio.svg)

# Detailed Description
## Ef-Score Calculation
- Issue #47
- The LiveEfScore class includes the function `addAction`, that needs to be called every time a new action is added to a `Player` object. It automatically updates the `score` property to the current _Ef-Score_ based on all actions the player has performed during the current game
- Analogously, the `revertAction` function needs to be called every time an action is removed (in case of accidentally wrong user input) and automatically updates the _Ef-Score_ accordingly