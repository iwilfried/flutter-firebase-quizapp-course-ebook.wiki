Create an App
Create an app with a bundle ID. Choose any bundle ID you’d like, following the reverse domain naming convention.

command line
flutter create --org io.fireship myapp
Dependencies
The current version of this course uses the following dependencies. For the most reliable results, you should use the same versions.

Flutter & Firebase regularly update these packages and later versions may break the code in this course, so update them at your own risk.

The first step to creating a flutter app is to run flutter create from the command line. It is always good to have already a bundle iD, even if you don't need it now but later

We use the reverse domain name format
here: io.fireship.quizapp

we could already create the app like.:
$ flutter create --org io.fireship myapp(quizapp)

so open it up on your directory.
The two most important files you are familiar with 
pubspec.yml file  there are packages which you install from pub.dev. As the example you see here the pubspec.yml file for the project. In the moment many are commented out, but we bring them in step by step. That makes sure we work with the same dependencies.
Only thing I want to modify is the app title at the top. If you save it then you will notice that all the packages gets installed in the background - flutter pub get: running
The other important file is the main.dart file. This is the main entry point into the flutter app.
Right at the bottom you should see a connection to a device. It will find automatically an emulator on your system. If you connect am android emulaor which comes up  in the window. 
If you now enter Flutter run on your command line then you see the output on the emulator. It brings up the example counter app from the flutter create command. If you look around in your code you should see a blue box at the line numbers. Change it to red. Normally you have to run the entire app again to see the change. In Fluttert you only need to type r to hot reload the app. Sometimes you need to restart the whole app with capital R. Hot Restart.











pubspec.yaml
name: REPLACE_WITH_YOUR_APP_NAME
description: A new Flutter project.
publish_to: 'none'


version: 1.0.0+1

environment:
  sdk: ">=2.12.0 <3.0.0"

dependencies:
  flutter:
    sdk: flutter

  cupertino_icons: ^1.0.2
  #firebase_core: 1.8.0
  #cloud_firestore: 2.5.0
  #firebase_auth: 3.1.4
  #google_sign_in: 5.2.0
  #sign_in_with_apple: 3.2.0
  #crypto: 3.0.1
  #font_awesome_flutter: 9.2.0
  #google_fonts: 2.1.0
  #provider: 6.0.1
  #rxdart: 0.27.2
  #json_annotation: 4.3.0

dev_dependencies:
  flutter_test:
    sdk: flutter

  flutter_lints: ^1.0.0

  #build_runner: 2.1.4
  #json_serializable: 6.0.0

flutter:
  uses-material-design: true

  #To add assets to your application, add an assets section, like this:
  #assets:
  #- assets/
  #- assets/covers/
  #- assets/congrats.gif