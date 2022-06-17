
  # Implement player bar with eff scores (Issue #91, #128)
  [ef_score_bar.dart]

First implementation (Issue #91):     
![Bildschirmfoto_von_2022-05-29_17-56-57](uploads/ec68669b1698f9db502253d858ec8719/Bildschirmfoto_von_2022-05-29_17-56-57.png)        ![Bildschirmfoto_von_2022-05-29_17-57-17](uploads/8e7ba4a36f05f43897b9a0094cd46d09/Bildschirmfoto_von_2022-05-29_17-57-17.png)        ![Bildschirmfoto_von_2022-05-29_17-57-29](uploads/03d4f2c28b58ce2a37ba0b28d02c6ec1/Bildschirmfoto_von_2022-05-29_17-57-29.png)

Second implementation (Issue #128)      
![Bildschirmfoto_von_2022-06-02_17-35-35](uploads/73ea7a12cae8c664486342d4d3ee9126/Bildschirmfoto_von_2022-06-02_17-35-35.png)                 ![Bildschirmfoto_von_2022-06-02_17-36-21](uploads/61cc01b78787876cb112b7471b69736f/Bildschirmfoto_von_2022-06-02_17-36-21.png)

Third implementation (Issue #128)    
![Bildschirmfoto_von_2022-06-08_11-20-04](uploads/6647de8db67a8b55ff2dc224add0b014/Bildschirmfoto_von_2022-06-08_11-20-04.png)

- For the colorcoding of the efscore Flutters [Rainbow Class](https://pub.dev/packages/rainbow_color) is used.

- Widget *ButtonBar*: Widget that builds the column with buttons for both permanent efscore bar and player changing popup. The list of Buttons is given as parameter and Flutters [ListView Class](https://api.flutter.dev/flutter/widgets/ListView-class.html) is used to arrange them in a list.

- Widget *EfScoreBar*: The main Widget representing the button ef-score bar with use of *ButtonBar* and builds all neccessary buttons for the player on field.

- Function *showPopup*: Uses Flutters [AlertDialog Class](https://api.flutter.dev/flutter/material/AlertDialog-class.html) to open a Popup and *ButtonBar* to show the buttons. The function is called by pressing a button on ef-score bar or the plus button in the first popup.

- Function *buildPlayerButton*: Returns a *Container* with a transparent *TextButton* und a Container which contains the layout as Obx Widget. Obx Widget means, that our state control library Get is used to change the buttons content after a global variable changed. Here it is needed to update the buttons after a player was changed. When pressing it, a popup menu opens.

- Function *buildPopupPlayerButton*: Similar to *buildPlayerButton* but with the functionality of a popup button: When pressing it, a player is changed.

- Function *buildPlusButton*: Builds the Plus-Button which is shown in the first popup after pressing a player. Pressing it, *showPopup* function is called and opens a popup with all players which are not on the field.

- Function *getButton*: Returns a *Container* with the button layout for both player bar button and popup bar button.