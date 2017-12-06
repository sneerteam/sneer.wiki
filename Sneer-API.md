Set up your [[Android Development Environment]].

Make sure you are using the latest Sneer release:
- [Play store release](https://play.google.com/store/apps/details?id=sneer.main) for your device.
- [Latest APK](https://github.com/sneerteam/sneer/releases/latest) for your emulator.

Create or open the Android app you wish to enhance with sovereign features.

API 16 (Android 4.1) is the minimum level supported by Sneer.

### AndroidManifest.xml File
Add this line to the **application** section:
```
<meta-data android:name="SneerApp" android:value=""/>
```
Make sure all activities to be launched within Sneer conversations look like this:
```
    <activity
        android:name=".MyActivity"
        android:excludeFromRecents="true"
        android:exported="true">
        ...
    </activity>
```

### APIs
Choose what you want each Activity to do:
- Send [[Text Messages|Text Message API]]
- Host interactive [[Partner Sessions]]

### Run
Run your app on a device with Sneer installed. Sneer will detect it automatically and add its activity to the conversation app list. Your activity will be started when the user taps it.

### Be Seen
Publish your app on the play store with "SneerApp" in the description. It will be shown in [this list](https://play.google.com/store/search?q=SneerApp) when users click the "Find Apps" button in Sneer.

Aim for simple, awesome apps.