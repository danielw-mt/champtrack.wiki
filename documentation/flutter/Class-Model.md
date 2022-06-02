![class_diagram_draft.drawio_1_.svg](uploads/7f8c6b34a54edcd2e8110f7aa3de7677/class_diagram_draft.drawio_1_.svg)

# Detailed Description
## Ef-Score Calculation
- Issue #47
- The LiveEfScore class includes the function `addAction`, that needs to be called every time a new action is added to a `Player` object. It automatically updates the `score` property to the current _Ef-Score_ based on all actions the player has performed during the current game
- Analogously, the `revertAction` function needs to be called every time an action is removed (in case of accidentally wrong user input) and automatically updates the _Ef-Score_ accordingly