Install Flutter
Add Flutter to your Path
Run flutter doctor
Download Android Studio and configure an Emulator.
Download XCode (macOS only)


In this video, we look for installation and setup as well as all the tools for mobile development on iOs and Android. We want to go to the install instructions in the official doc. The process is basically the same for windows and macOS. I'm using Windows here. If you want to launch later on the apple app store I recommend using macOS.
The first thing I want to do is to download the zip file from the documentation.
https://docs.flutter.dev/get-started/install
flutter_windows_2.8.1-stable.zip
Download it anywhere you like and extract it to somewhere that is not in the program files directory. On my system I have it extracted to c:\src directory. It contains a bunch of files. The important one here is the flutter console bring up a terminal session running in flutter SDK. You are managing a flutter project, you use the command line all the time.

Add the flutter bin directory to your path of the environment variable and have it available everywhere.
I'm using the integrated terminal in VS code along with windows powershell

PS C:\Users\User\Documents\Development\flutter> flutter --version
Flutter 2.8.1 • channel stable • https://github.com/flutter/flutter.git
Framework • revision 77d935af4d (6 weeks ago) • 2021-12-16 08:37:33 -0800
Engine • revision 890a5fca2e
Tools • Dart 2.15.1
PS C:\Users\User\Documents\Development\flutter>


run flutter version to make sure your installation was successful. For the remainder of the setup run flutter doctor to have the CLI tell us exactly what we need. and what is not yet installed. If you install Android Studio, you can use the AVD Manager to connect an emulator. If you have the necessary options installed you can configure your VS code IDE. 
Extensions are:
Flutter









 

 WELCOME to the Flutter Console.
 ===============================================================================

 Use the console below this message to interact with the "flutter" command.
 Run "flutter doctor" to check if your system is ready to run Flutter apps.
 Run "flutter create <app_name>" to create a new Flutter project.

 Run "flutter help" to see all available commands.

 Want to use an IDE to interact with Flutter? https://flutter.dev/ide-setup/

 Want to run the "flutter" command from any Command Prompt or PowerShell window?
 Add Flutter to your PATH: https://flutter.dev/setup-windows/#update-your-path

 ===============================================================================

C:\Users\User>
