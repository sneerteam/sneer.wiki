###Android Studio
* Download and install [Oracle JDK version 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Do not use OpenJDK because Android Studio will be very slow.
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

###Android SDK Build Tools
* Open the SDK Manager using the menu button in Android Studio
* Select and install "Android SDK Build-tools" revision 22.0.1

###Android Emulator

(The [Genymotion](https://www.genymotion.com/#!/download) emulator is easier to use and works better that the official AVDs below.)

**Accelerating your AVD Emulator**
* It might be slow by default on Windows. To accelerate it, follow [this tutorial](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager)

![](http://i.imgur.com/7WmcaJK.png)
* Create one or more Android Virtual Devices (AVDs) using Android Studio
* Set the Android API to level 16 or greater [_Managing AVDs with AVD Manager_](https://developer.android.com/tools/devices/managing-avds.html)
* **Make sure you choose a "x86" device image or it will be slow!**

###Optional: Google Play Services such as Maps
Sneer runs without Google Play Services. If you want to write an app using them, follow [[these instructions|Using Google Play Services such as Maps]].