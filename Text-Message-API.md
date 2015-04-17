* Follow our [[Android Development Environment Installation]] steps.

* Create your new Android app project.

* On your AndroidManifest.xml file remove this line from the main activity because your app will be launched by Sneer:
```
    <category android:name="android.intent.category.LAUNCHER" />
```
* And add this one inside the "application" section:
```
    <meta-data android:name="SneerApp" android:value=""/>
```
* Your app can only have one activity, for now.

* Run your app on a device with Sneer installed. Sneer will detect it automatically and add its activity to the conversation app list. Your activity will be started when the user clicks on the list.

* To send a text message in the Sneer conversation, your activity calls one line:
```
    startService(getIntent().<Intent>getParcelableExtra("SEND_MESSAGE").setAction("Your message!"));
    
```
* Publish your app on the play store with SneerApp in the description. It will be shown in [this list](https://play.google.com/store/search?q=SneerApp) when users click the "Find Apps" button in Sneer.

* Build awesome apps. :)