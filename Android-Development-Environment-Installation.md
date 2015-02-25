###Installing Android Studio
* Download and install [Oracle JDK 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (if you use OpenJDK, Android Studio will be very slow)
* Set the [JDK environment variables](http://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
 * For Linux users: When setting environment variables, use [system-wide environment variables] (https://help.ubuntu.com/community/EnvironmentVariables#System-wide_environment_variables) 
* Download and install [Android Studio](http://developer.android.com/sdk/index.html)
 * when asked, choose to also install the Android SDK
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

###Installing additional packages in the Android SDK
* Open the SDK Manager in the Android SDK installation folder
* Select and install "Android SDK Build-tools" revision 19.1

###Setting Up the Android Emulator

**Android Virtual Devices (AVDs) Included in Android Studio**

![](http://i.imgur.com/7WmcaJK.png)

> **Accelerating your AVD Emulator**
* It will be VERY, VERY slow by default. To accelerate it significantly, follow [this tutorial](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager)

Other emulators such as [Genymotion](https://www.genymotion.com/#!/download) work too.


(Do I need to download stuff using the SDK Manager?)


###Running Sneer

* **Clone the [Sneer repository](https://github.com/sneerteam/sneer).**
* **Sneer is a Gradle project. Import it in Android Studio.**
 * use the Quick Start dialog, or select File > Import Project...
 * select the sneer project root folder (where build.gradle and gradle.properties are)
* **Start an Emulator with an Android API 16 to 19.**
 * [_Managing AVDs with AVD Manager_](https://developer.android.com/tools/devices/managing-avds.html)
* **Edit run configurations set with module "android-main".**
 * Select the button "Run/Debug Configuration" then select the "android.main" option.
 * ![](http://i.imgur.com/RacOFHi.png)
* **Run Sneer in the Emulator.**
 * click on "run" or press Shift+F10.
 * ![](http://i.imgur.com/q9UtHuZ.png)
 * select an active emulator or launch one.
 * ![](http://i.imgur.com/xMlKWSQ.png)
 * fill in your Sneer details then click "back"
 * ![](http://i.imgur.com/21noQEs.png)

###Optional: Adding Google Play Services such as Maps
Sneer runs without Google Play Services but a few features like using google maps will not be available. If you really, really want them, follow [[these instructions|Using Google Play Services such as Maps]].


#Enjoy!