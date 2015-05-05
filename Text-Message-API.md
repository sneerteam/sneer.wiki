A dependency-free, one-line API.

* If you are new to Android, you can follow our [[Android Development Environment Installation]] steps.

* Create your new Android app project.

###AndroidManifest.xml File
* Add this line to the application section:
```
<meta-data android:name="SneerApp" android:value=""/>
```
* Remove the following line because your app will be launched by Sneer, not by the Android launcher:
```
    <category android:name="android.intent.category.LAUNCHER" />
```
* Make sure your activity looks like this:
```
    <activity
        android:name=".MyActivity"
        android:excludeFromRecents="true"
        android:exported="true">
        ...
    </activity>
```
* Make sure your app has only one activity, for now.

###Sending a Text Message

* Run your app on a device with Sneer installed. Sneer will detect it automatically and add its activity to the conversation app list. Your activity will be started when the user clicks on the list.

* To send a text message in the Sneer conversation, call this line from your activity:
```
    startService(getIntent().<Intent>getParcelableExtra("SEND_MESSAGE").setAction("Your message!"));
    
```
###Important
* Publish your app on the play store with "SneerApp" in the description. It will be shown in [this list](https://play.google.com/store/search?q=SneerApp) when users click the "Find Apps" button in Sneer.

* Aim for simple, awesome apps.