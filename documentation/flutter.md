# Installation
See https://docs.flutter.dev/get-started/install

The dependencies from the pubspec.yaml file need to be installed using flutter pug get in the root folder of the app directory.

# App Architecture
Following this guide: https://medium.com/flutter-community/flutter-scalable-folder-files-structure-8f860faafebd

main.dart
- screens *main dart file of each screen referencing widgets*
- data *database and firebase functionality*
- utils *services, helper methods, ui helpers*
- widgets *custom widgets like buttons and similar. These elements can be referenced inside the screen files*


# State Managment
We rely on a simple state management approach using the [getX package](https://pub.dev/packages/get). This package is also used for route managment (switching between screens). 

For each screen there is a controller in the controllers folder. It serves for storing all the state variables. When a parent is observing using Obx all the children have access to a controller. 