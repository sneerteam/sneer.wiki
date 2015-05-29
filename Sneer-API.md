- Set up your [[Android Development Environment]]

- Download the [latest Sneer APK](https://github.com/sneerteam/sneer/releases/latest) and install it on to your emulator (for Genymotion, just drag it onto the emulator window).

- Create or import the Android app you wish to enhance with sovereign features.

###AndroidManifest.xml File
* Add this line to the application section:
```
<meta-data android:name="SneerApp" android:value=""/>
```
* Make sure the activities to be launched within Sneer conversations look like this:
```
    <activity
        android:name=".MyActivity"
        android:excludeFromRecents="true"
        android:exported="true">
        ...
    </activity>
```
Choose what you want your app to do:
  - Send [Text Messages](Text Message API)
  - Host [[Partner Sessions]]

* Run your app on a device with Sneer installed. Sneer will detect it automatically and add its activity to the conversation app list. Your activity will be started when the user taps it.

###Important
* Publish your app on the play store with "SneerApp" in the description. It will be shown in [this list](https://play.google.com/store/search?q=SneerApp) when users click the "Find Apps" button in Sneer.

* Aim for simple, awesome apps.