###Android Studio
* Download and install [Oracle JDK 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (if you use OpenJDK, Android Studio will be very slow).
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
* Open the SDK Manager in the Android SDK installation folder
* Select and install "Android SDK Build-tools" revision 19.1

###Leiningen

* Install it: http://leiningen.org/#install
* Run: ```lein downgrade 2.4.0```

###Android Emulator

**Android Virtual Devices (AVDs) Included in Android Studio**

![](http://i.imgur.com/7WmcaJK.png)

> **Accelerating your AVD Emulator**
* It will be VERY, VERY slow by default. To accelerate it significantly, follow [this tutorial](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager)

Other emulators such as [Genymotion](https://www.genymotion.com/#!/download) work too.

http://leiningen.org/

###Sneer

* **Clone the [Sneer repository](https://github.com/sneerteam/sneer).**
* **Before importing it in Android Studio, run the following command from the command line:**
   * ```./reset-environment.sh``` _(if you are on Windows, use the Git Shell that ships with Github for Windows)_
*  **Importing the projects in Android Studio**
  *  use the Quick Start dialog, or select File > Import Project...
  *  first select the build.gradle on the sneer root folder
  *  wait until the project is ready
  *  now open the Import Project dialog again and point it to the build.gradle on the android/ folder and import it
* **At this point you should have both Sneer projects (core & android) open in separate Android Studio windows. If so, it's time to run the android project.**
* **Start an Emulator with an Android API 16 to 19.**
 * [_Managing AVDs with AVD Manager_](https://developer.android.com/tools/devices/managing-avds.html)
* **Choose the "android-main" Run Configuration.**
 ![](http://i.imgur.com/eBmWESf.png)
* **Run Sneer in the Emulator.**
 * click on "run" or press Shift+F10.
![](http://i.imgur.com/q9UtHuZ.png)
 * select an active emulator or launch one.
![](http://i.imgur.com/xMlKWSQ.png)

There you go:    
![](http://i.imgur.com/21noQEs.png)

###Optional: Google Play Services such as Maps
Sneer runs without Google Play Services but a few features like using google maps will not be available. If you really, really want them, follow [[these instructions|Using Google Play Services such as Maps]].


#Enjoy!