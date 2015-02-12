###Installing Android Studio
* Download and install [Oracle JDK 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (if you use OpenJDK Android Studio will be very slow)
* Set the [JDK environment variables](http://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
* Download and install [Android Studio and SDK tools](http://developer.android.com/sdk/index.html)
* Set the Android Studio enviroment variables:

        Run on your terminal:
          Mac OS X:
           export ANDROID_HOME=/<installation location>/android-sdk-macosx
           export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
          Linux:
           export ANDROID_HOME=/<installation location>/android-sdk-linux
           export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
          Windows:
           set ANDROID_HOME=C:\<installation location>\android-sdk-windows
           set PATH=%PATH%;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools

###Setting Up Emulator

**Option 1: Android AVD Included in Android Studio**

![](http://i.imgur.com/7WmcaJK.png)

> **Accelerating your AVD Emulator** (optional)
* For any operating system follow [this tutorial](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager)


**Option 2: Genymotion**

* Download [Genymotion VM](https://www.genymotion.com/#!/download)

> **Adding Google Play Services** (optional)
_Sneer runs without Google Play Services. A few features like using google maps will not be available._
* Download [Genymotion ARM translation](http://filetrip.net/dl?4SUOrdcMRv)
* Flash it on your emulator. (drag and drop the archive on an emulator running and install)
* Reboot your emulator. (run _adb reboot_)
* Download the correct GApps for your Android version. You can find some of them in [this link](https://gist.github.com/wbroek/9321145).
* Flash it and Reboot your emulator, as before.
* In order to correct a bug on Google Play Services crashing, add a Google Account to your emulator and update the services. You can follow the 8 to 14 steps from [this tutorial](http://goo.gl/dnzoug).




###Running Sneer

* Clone the [Sneer repository](https://github.com/sneerteam/sneer).
* Import Sneer in Android Studio as a "Non-Android Studio Project". (Sneer is a gradle project)
* Run an Emulator set with an API 16 or above.
* Edit run configurations set with module "android-main".
* Run Sneer in the Emulator.

#Enjoy!