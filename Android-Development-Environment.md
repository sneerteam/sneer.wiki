### Android Studio
* Download and install [Oracle JDK version 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Do not use OpenJDK because Android Studio will be very slow and buggy.
* [Set the JAVA_HOME environment variable](https://www.google.com.br/search?q=java_home+setting).
 * Important for Linux users: When setting environment variables, use [system-wide environment variables](https://help.ubuntu.com/community/EnvironmentVariables#System-wide_environment_variables).
* Download and install [Android Studio](http://developer.android.com/sdk/index.html) including the Android SDK.
* Set the Android environment variables:
        
          Mac OS X:
           ANDROID_HOME=<Android SDK install path>
           PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
          Linux:
           ANDROID_HOME=<Android SDK install path>
           PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
          Windows:
           ANDROID_HOME=<Android SDK install path>
           PATH=%PATH%;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools

### Android Emulator

* Install the [Genymotion](https://www.genymotion.com/#!/download) emulator. It is easier to use and works better that the Android Virtual Devices (AVDs) included in Android Studio.

* Create one or more Genymotion devices setting the Android API to level 16 or greater.

* Start the Genymotion device(s) you created. These devices will be automatically available in Android Studio when launching Android apps.

* Create a new, empty Android Studio app project from the available templates and run it just to make sure everything works.

### Optional: Google Play Services such as Maps
Sneer runs without Google Play Services. If you want to write an app using them, follow [[these instructions|Using Google Play Services such as Maps]].