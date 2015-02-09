###Installing Android Studio
* Download and install [_Oracle JDK_](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (if you use OpenJDK Android Studio will be very slow)
* Set the [JDK environment variables](http://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
* Download and install [_Android Studio_ and _SDK tools_](http://developer.android.com/sdk/index.html)
* Set the [Android Studio enviroment variables](https://spring.io/guides/gs/android/)

###Setting Emulator
**Genymotion**

* Download [Genymotion VM](https://www.genymotion.com/#!/download)

> **Adding Google Play Services**
* Download [Genymotion ARM translation](http://filetrip.net/dl?4SUOrdcMRv)
* Flash it on your emulator. (drag and drop the archive on an emulator running and install)
* Reboot your emulator. (run _adb reboot_)
* Download the correct GApps for your Android version. You can find some of them in [this link](https://gist.github.com/wbroek/9321145).
* Flash it and Reboot your emulator, as before.
* In order to correct a bug on Google Play Services crashing, add a Google Account to your emulator and update the services. You can follow the 8 to 14 steps from [this tutorial](http://goo.gl/dnzoug).

**Android Emulator**
* Android AVD:

![](http://i.imgur.com/7WmcaJK.png)

> **Fastening your AVD Emulator**
* For any operating system you can find help [here](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager)


###Running Sneer

