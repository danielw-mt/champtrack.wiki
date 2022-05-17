Google Account with Janina's phonenumber:
madlabhandball@gmail.com   
The Google Account is used for Firebase Database.
We use Firestore service from Firebase as this shall provide also local storage.

## Use Firebase in the Flutter project
To use firebase in our Flutter project you need to install the plugin with *flutter pub add cloud_firestore* or just push *pub get* in your IDE.  
Find the project in the Firebase Dashboard: https://console.firebase.google.com/u/1/.

# Set up (needed to do once)
followed https://firebase.google.com/docs/firestore/quickstart?authuser=1:
## Set Up Cloud Firestore DB
The project is called *Handball Performance Tracker*.
We used "Testmodus" as Security mode and europe-central as storage place for the Firestore Database.
Find the project in the Firebase Dashboard: https://console.firebase.google.com/u/1/.
## Add Firestore project to our flutter project 
followed https://firebase.google.com/docs/flutter/setup?authuser=1&platform=ios:  
Used Commands:  

curl -sL https://firebase.tools | bash  
firebase login (with group gmail account)  
dart pub global activate flutterfire_cli  
flutterfire configure --project=handball-performance-tracker  



