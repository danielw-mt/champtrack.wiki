# Portrait Mode
As soon as the main screen is opened the app is forced into portrait mode.

_mainScreen.dart_

` 
SystemChrome.setPreferredOrientations([
      DeviceOrientation.landscapeRight,
      DeviceOrientation.landscapeLeft,
    ]);
`

# Get coordinates of a click on screen (Issue #52)
The flutter class [**GestureDetector**](https://api.flutter.dev/flutter/widgets/GestureDetector-class.html) is used which has an attribute onTapDown where you can insert a function of TabDownDetails. TabDownDetails *details* carries information about the coordinates on the screen. *details.globalPosition* gives the global coordinates of the whole screen. We need *details.localPosition* which gives the local position of its parent, which is the field image in our case.  


# Handball field to determine action location (Issue #54)
To be able to select the location where a palyer performed an action, we decided to show a halffield on the screen.
To switch between attack and defense, the app user can swich between right and left field view (the swich possibility will be implemented later).

The screen looks like this:

![Bildschirmfoto_von_2022-05-20_09-05-15](uploads/8a147bcde225445d38a4d0ce23fdfbc8/Bildschirmfoto_von_2022-05-20_09-05-15.png)

![Bildschirmfoto_von_2022-05-20_09-07-22](uploads/edd18445ad2bf0b5411c8d8ee85f4275/Bildschirmfoto_von_2022-05-20_09-07-22.png)

![Bildschirmfoto_von_2022-05-20_09-10-13](uploads/9f6ebd4dd5c6012d56363434a6a1a1b6/Bildschirmfoto_von_2022-05-20_09-10-13.png)


right side example:

![Bildschirmfoto_von_2022-05-20_08-45-31](uploads/1956dcf40a387f2e68086e5715f43a42/Bildschirmfoto_von_2022-05-20_08-45-31.png)

### *fieldSizeParameter.dart*: For adaption of geometric parameters.
- **fieldWidth**, **fieldHeight**: dart.ui library is used to get the number of pixels of the device in width and height. Only a fraction of those pixels can be used, so not the whole screen is used for the field. In the example images the whole width but only 80% of the height is taken.

The following parameters should not be hardcoded but taken as a fraction from *fieldWith* and *fieldHeight*.
- **sixMeterRadiusX**: Radius of the smaller ellipse in horizontal direction.
- **sixMeterRadiusY**: Radius of the smaller ellipse in vertical direction.
- **nineMeterRadiusX**: Radius of the bigger ellipse in horizontal direction.
- **nineMeterRadiusY**: Radius of the bigger ellipse in vertical direction.

The sector borders are simply lines which are desctibed by y=**gradient** * x + **yIntercept**
- **gradients**: List of gradients of the sector borders.
- **yIntercepts**: List of y intercepts of the sector borders.

### *main_screen/field.dart*: 
The widget which paints the field and handles the coordinates is called CustomField. The flutter class CustomPaint is used for painting the geometries which carries the GestureDetector as child to get the coordinates. What had to be implemented is the Painter for CustomPaint (*FieldPainter*) and the handling of the coordinates (*SectorCalc*), both can be found in helper.dart.  
With the parameter *bool leftSide* the shown field side can be changed.

### *main_screen_field_helper.dart*:
- **FieldPainter**: The geometries to be painted are defined in the function *paint*. Therefore, the parameter from fieldSizeParameter.dart are used.
  - The two ellipses (*canvas.drawOval*) are defined by their center, width and height. Width is ...MeterRadiusX * 2, height is ...MeterRadiusY * 2 and the center y-position is fieldHeigh / 2. The center x-position depends on if the left or right side is depicted, it is 0 or fieldWidth, respectively.
  - The sector borders (*canvas.drawLine*) are defined by two points, the start and end point of the line.
  To draw a line you need two points: (x1,y1) and (x2,y2).   
  (x1,y1) is given: x1 is 0 for left side, fieldWidth for right side and y1 is the given y intercept.   
  (x2,y2) needs to be calculated:
    - for the left side we define x2=fieldWidth and put it into the given line equation (gradient*x2+y_intercept)
    - for the right side we know gradient_right = -gradient_left and with this we calculate the y intercept.
     So we also have a line equation and can put x2 into it to get y2.

- **SectorCalc**: Class to calculate if a click was inside or outside a section. It takes x and y coordinates from GestureDetector and has functions which say if a click was inside or outside:
  - *inSixMeterEllipse()*, *inNineMeterEllipse()*: It is checked if 

    ```math
    \frac{x²}{...MeterRadiusX²}+\frac{y²}{...MeterRadiusY²} <= 1
    

  - *inSector()*: Calculates if a point (x,y) is between two sector borders. Goes through each line defined by gradient and y intercept in *fieldSizeParameter.dart* and checks with    
*gradient * x + yIntercept <= y*    
if (x,y) is below this border and with   
*lowerGradient * x + lowerIntercept > y*   
if (x,y) is still above the border below.


# Swipe between left and right field side (Issue #65)
To swipe between the painting of left and right field side, the flutter class [**PageView**](https://api.flutter.dev/flutter/widgets/PageView-class.html) is used. It takes as children the Widgets to swipe between, so in our case CustomField(leftSide: true) and CustomField(leftSide: false) which depicts the field on left and right side respectively.
It is important to put the PageView or the Widget returning the PageView inside a SizedBox, otherwise there will be a rendering error.


# Adapt field visualization to UI draft (Issue #89)
![Bildschirmfoto_von_2022-05-26_12-00-16](uploads/a2a44e5e20c3ae6e3eed4123b9b7be13/Bildschirmfoto_von_2022-05-26_12-00-16.png)![Bildschirmfoto_von_2022-05-26_12-35-52](uploads/659f379c3ee2e3914cb115bab6142ab0/Bildschirmfoto_von_2022-05-26_12-35-52.png)

- [main_screen_field_helper.dart] Change colors: The colors can be changed easily in the *drawOval* function of *FieldPainter*.


- [main_screen_field_helper.dart] Add 7m line: The line is added with the *drawLine* function of *CustomPainter* in *FieldPainter*. It is defined by two points: (x1,y1) and (x2,y2). As the line is vertical, it is x1=x2 and is the first third between 6m and 9m line. y1 is a bit above halve the field height and y2 is a bit below. 


- [main_screen_field_helper.dart] Add dashed 9m line: It is not supported well to draw dashes in flutter ([stackoverflow](https://stackoverflow.com/questions/55858914/draw-dashed-arc-with-flutter)), a new CustomPainter *DashedPathPainter* is added, the code is taken mainly from [stackoverflow](https://stackoverflow.com/questions/54019785/how-to-add-line-dash-in-flutter). It uses the function *drawPath* from CustomPainter, to convert the geometry (in our case the 9m oval) into a path and alternately draws a dash and a gap along the path.  
  [field.dart] *CustomField* is adapted, so it uses a Stack to paint *DashedPathPainter* and *FieldPainter*.


- [mainScreen.dart] Add border. A border is added around the field which has the same thickness as the 7m line and 9m dashed line. Therefore, a Container is added which takes the FieldSwitch as child and has the parameter *border: Border.all(width: fieldSizeParameter.lineSize))*.


- [fieldSizeParameter.dart] Expand height to available height and set field width to a fix proportion of the height, so the field has the same aspect ratio for different screen ratios. The available screen heigh is *screenHeight - toolbarHeight - paddingBottom - paddingTop - lineSize * 2*. So it takes all the height of the screen minus the height of the toolbar (*toolbarHeight*), other device specific bars on top and bottom (*paddingBottom*, *paddingTop*) and the upper and lower border around the field (*lineSize*). The field height is set to min(availableScreenHeight, screenWidth), so if the screen width is smaller than the screen height, the field is not expanded along the available height but a bit shorter, so the field width always fits on the screen and leaves space for other features. (Issue #131)


- [main_screen_field_helper.dart] The lines indicating the sectors are removed in *FieldPainter*. As the painting is independent of the recognition of the sectors, the functionality to get the sector a click was in is still working.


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