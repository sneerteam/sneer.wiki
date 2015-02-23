Sneer runs without Google Play Services but a few features like using Google Maps will not be available. If you want them on your emulator, here are the instructions:

### Option 1: Android SDK Emulator (AVD)

We have not tried Google Play Services on an AVD yet. If you do, please send us the instructions to add here.

### Option 2: Genymotion Emulator
* Install [Genymotion](https://www.genymotion.com/#!/download)
* Download [Genymotion ARM translation](http://filetrip.net/dl?4SUOrdcMRv)
* Flash it on your emulator. (drag and drop the archive on an emulator running and install)
* Reboot your emulator. (run _adb reboot_)
* Download the correct GApps for your Android version. You can find some of them in [this link](https://gist.github.com/wbroek/9321145).
* Flash it and Reboot your emulator, as before.
* In order to correct a bug on Google Play Services crashing, add a Google Account to your emulator and update the services. You can follow the 8 to 14 steps from [this tutorial](http://goo.gl/dnzoug).