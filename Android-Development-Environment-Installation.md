Klaus is still editing (Monday 2015/FEB/23). Please wait...

###Installing Android Studio
* Download and install [Oracle JDK 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (if you use OpenJDK Android Studio will be very slow)
* Set the [JDK environment variables](http://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
* Download and install [Android Studio and SDK tools](http://developer.android.com/sdk/index.html)
* Set the Android Studio environment variables:
        
          Mac OS X:
           ANDROID_HOME=/<installation location>/android-sdk-macosx
           PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
          Linux:
           ANDROID_HOME=/<installation location>/android-sdk-linux
           PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
          Windows:
           ANDROID_HOME=C:\<installation location>\android-sdk-windows
           PATH=%PATH%;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools

> [Help with environment variables on Linux](https://help.ubuntu.com/community/EnvironmentVariables) 

###Setting Up Emulator

**Android Virtual Devices (AVDs) Included in Android Studio**

![](http://i.imgur.com/7WmcaJK.png)

> **Accelerating your AVD Emulator**
* It will be VERY, VERY slow by default. To accelerate it, follow [this tutorial](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager)

Sneer will also work with other emulators such as [Genymotion](https://www.genymotion.com/#!/download).

(From here up, I believe the instructions are OK. From here down, I believe some instructions need to be much more specific/detailed. Klaus)

(Do I need to download stuff using the SDK Manager?)

###Running Sneer

* Clone the [Sneer repository](https://github.com/sneerteam/sneer).
* Import Sneer in Android Studio as a "Non-Android Studio Project". (Sneer is a gradle project)
How?
* Run an Emulator set with an API 16 or above.
How?
* Edit run configurations set with module "android-main".
How??
* Run Sneer in the Emulator.
How?

###Optional: Adding Google Play Services such as Maps
_Sneer runs without Google Play Services but a few features like using google maps will not be available._
* Download [Genymotion ARM translation](http://filetrip.net/dl?4SUOrdcMRv)
* Flash it on your emulator. (drag and drop the archive on an emulator running and install)
* Reboot your emulator. (run _adb reboot_)
* Download the correct GApps for your Android version. You can find some of them in [this link](https://gist.github.com/wbroek/9321145).
* Flash it and Reboot your emulator, as before.
* In order to correct a bug on Google Play Services crashing, add a Google Account to your emulator and update the services. You can follow the 8 to 14 steps from [this tutorial](http://goo.gl/dnzoug).


#Enjoy!