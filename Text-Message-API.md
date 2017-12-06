This is a dependency-free, one-line API:
```
    startService(getIntent().<Intent>getParcelableExtra("SEND_MESSAGE").setAction("Your message!"));
```
To send a text message in the Sneer conversation, call the line above from your activity.

### Important
Remove the following line from your AndroidManifest.xml file because the above will throw an exception if your activity is launched outside of Sneer by the regular Android launcher:
```
    <category android:name="android.intent.category.LAUNCHER" />
```
