This page shows you how to develop and make changes to the Sneer's main app. It's only for UI development and uses a simulator to populate lists and show content. Take a look at the classes ConversationListSim and ActionBusSim. You can change it or create your own sim.

If you want to develop for the Sneer core go to [this page](https://github.com/sneerteam/sneer/wiki/Core-Development-Environment).

###Android Studio
* Please be sure to follow our [[Android Development Environment]] installation tutorial.

###Android SDK Build Tools
* Open the SDK Manager using the menu button in Android Studio
* Select and install "Android SDK Build-tools" revision 22.0.1

###Sneer
* Clone the [Sneer repository](https://github.com/sneerteam/sneer).
* In the sneer directory run:
   * ```./reset-environment-for-sims.sh``` (To run it on Windows, use the Git Shell that ships with Github for Windows)
*  Import the projects in Android Studio
  *  Use the Quick Start "Open Non-Android Studio Project" option or select File > Import Project...
  *  Import build.gradle in the sneer/android folder.
* **Choose the "android-main" Run Configuration.**

![](http://i.imgur.com/eBmWESf.png)

* **Open the "Edit Configurarions..." for "android-main".**

![](http://i.imgur.com/zyAee4U.png)

* **Change it to launch the "ConversationListActivity" and click OK.**

![](http://i.imgur.com/an96SCs.png)

* **Run Sneer in an Emulator, such as [Genymotion](https://www.genymotion.com) using Android API 16 or higher.**
 * click on "run" or press Shift+F10.
![](http://i.imgur.com/q9UtHuZ.png)
 * select an active emulator or launch one.
![](http://i.imgur.com/xMlKWSQ.png)

There you go:    
![](http://i.imgur.com/o05xwI4.png)