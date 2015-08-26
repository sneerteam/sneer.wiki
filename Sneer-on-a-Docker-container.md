0 - [Install Genymotion](https://www.genymotion.com/) and create a virtual device (api 16+)

1 - [Install Docker](http://docs.docker.com/linux/step_one/)

2 - ```git clone https://github.com/sneerteam/sneer.git```

3 - ```cd sneer```

4 - ```make build``` download all required tools

5 - ```make hack```  starts Android Studio

6 - Import /workspace/build.gradle

7 - Open the terminal inside Android Studio and run ```./reset-environment-skummet.sh```

8 - Import /workspace/android/build.gradle

9 - Run it on your device or on Genymotion 