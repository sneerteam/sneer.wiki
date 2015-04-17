* Follow our [[Android Development Environment Installation]] steps.

* Create your new Android app project.

* Add one line to your AndroidManifest.xml file inside the "application" section:
```
    <meta-data android:name="SneerApp" android:value=""/>
```

* Your app can only have one activity, for now.

* Run your app on a device with Sneer installed. Sneer will detect it automatically and add its activity to the conversation app list. Your activity will be started when the user clicks on the list.

* To send a text message in the Sneer conversation, your activity calls one line:
```
    startService(getIntent().<Intent>getParcelableExtra("SEND_MESSAGE").setAction("Your message!"));
    
```

* Build awesome apps. :)