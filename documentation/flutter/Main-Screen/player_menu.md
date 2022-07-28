# Player Selection Menu
A dialog just like the action tracker that pops up after an action is selected. You can select all players that are currently on the field to assign them an action. 

# Adapt player popup menu to UI draft (Issue #90)
Looks like this:   
![Bildschirmfoto_von_2022-05-27_09-38-19](uploads/f8355980807f06690b28887656b068c9/Bildschirmfoto_von_2022-05-27_09-38-19.png)   
[playermenu.dart]  
- Arrangement of popup menu contents:  
  The arrangement is depicted in the following images:   
![Bildschirmfoto_von_2022-05-27_09-37-19](uploads/bff5d85c5f15484915f6e2cef05dd37e/Bildschirmfoto_von_2022-05-27_09-37-19.png)  
   The Alert class was restructured and takes now a column (light orange) with 3 entries (dark orange): the "Spieler" Text, the horizontal line and the button arrangement.

  ![Bildschirmfoto_von_2022-05-27_09-40-37](uploads/c50e915b28e2cc3dc94bebdd16ac0f06/Bildschirmfoto_von_2022-05-27_09-40-37.png)  
 The button arrangement (light green) is a row with four entries (dark green): the first entry contains one player button and the others two.
  
- Arrangement of player button contents:   
  Each button contains a column with two entries: The first is *Stack* of buttonNumber text and t-shirt icon and the second the buttonText. For the right arrangement, all of those are centered inside the space they occupy. To have a similar appearance on different screen sizes, the height and width of the current screen is queried and sizes (like font size, icon size and button size) are determined relatively of those.

- Add T-Shirt Icon from FlutterIcon:   
  A Shirt Icon was downloaded from [FlutterIcon](https://www.fluttericon.com/). To add it to our project a [how-to](https://www.freecodecamp.org/news/how-to-add-custom-icons-to-your-flutter-application/) was followed.  
  You get a zip folder by downloading the icon. The included TTF file is copied to the asset folder and the pubspec.yaml file needs an additional entry under *fonts*. The included dart file is copied into the lib/utils folder. This dart class can now be used as IconData inside the Constructor of an Icon.

- Goal and Assist handling: Flutter state management Get is used to update the text on the upper right from "" to "Assist" after choosing a player for a goal. The color of this players button is changed also using get.

- after a player is selected the button where the player icon used to be will be change to no "assist" (#92)

# Make player menu switchable (Issue #294)
*PageView* widget is used to make the player menu switchable, like it was already used for the action menu. On the first page, all player on field are shown and on the second all other player which are in the team. The buttons are smaller if there are more than 8 players not on field: 
![Bildschirmfoto_von_2022-07-21_10-10-10](uploads/7891d7c646018e7e4bd2cc802f24eed5/Bildschirmfoto_von_2022-07-21_10-10-10.png)     
A new list *_playersToChange* was added to *TempController* which contains all player chosen for an action from players which are not on field. After the action is recorded, another player menu opens which asks to which player this one should be substituted. This can be closed, if a change is not wished.   
![Bildschirmfoto_von_2022-07-21_08-41-56](uploads/5c5c3118bbdf09dc1e2e618bd1197dc4/Bildschirmfoto_von_2022-07-21_08-41-56.png)
