- Set up your [[Sneer App Development Environment]]

- Create or import the Android app you wish to enhance with [Sneer](http://sneer.me).

###AndroidManifest.xml File
* Add this line to the application section:
```
<meta-data android:name="SneerApp" android:value=""/>
```
* Make sure your activities look like this:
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
  - Send [[Fancy Messages]]
  - Host [[Partner Sessions]]
  - Host [[Group Sessions]]
  - Rock the [[Tuplespace]]