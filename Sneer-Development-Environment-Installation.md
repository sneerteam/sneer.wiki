###Android Studio
* Please be sure to follow our [[Android Development Environment Installation]] tutorial.

###Android SDK Build Tools
* Open the SDK Manager using the menu button in Android Studio
* Select and install "Android SDK Build-tools" revision 22.0.1

###Leiningen
* Install it from here: http://leiningen.org/#install
* Run: ```lein downgrade 2.4.3``` (this will not work if you install lein using a package manager like apt-get)

###Sneer
* Clone the [Sneer repository](https://github.com/sneerteam/sneer).
* In the sneer directory run:
   * ```./reset-environment-skummet.sh``` (On Windows, use the Git Shell that ships with Github for Windows)
*  Import the projects in Android Studio
  *  Use the Quick Start "Open Non-Android Studio Project" option or select File > Import Project...
  *  Select build.gradle on the sneer/ root folder.
  *  Wait until the project is ready.
  *  Do the same to import build.gradle in the sneer/android folder.
* At this point you should have both Sneer projects (core & android) open in separate Android Studio windows. If so, it's time to run the android project.**
* **Choose the "android-main" Run Configuration.**

![](http://i.imgur.com/eBmWESf.png)
* **Run Sneer in an Emulator, such as [Genymotion](https://www.genymotion.com).**
 * click on "run" or press Shift+F10.
![](http://i.imgur.com/q9UtHuZ.png)
 * select an active emulator or launch one.
![](http://i.imgur.com/xMlKWSQ.png)

There you go:    
![](http://i.imgur.com/21noQEs.png)
