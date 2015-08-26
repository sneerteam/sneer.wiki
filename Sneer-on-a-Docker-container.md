1. [Install Genymotion](https://www.genymotion.com/) and create a virtual device (api 16+)

2. [Install Docker](http://docs.docker.com/linux/step_one/)

3. If you want to run docker without ```sudo```, make sure to create the docker group and add your user to it: ```sudo usermod -aG docker $USER```. Log out and log back in. This ensures your user is running with the correct permissions.

4. ```git clone https://github.com/sneerteam/sneer.git```

5. ```cd sneer```

6. ```make build``` to download all required tools

7. ```make hack```  to start Android Studio

8. Import /home/developer/sneer/build.gradle

9. Open the terminal inside Android Studio and run ```./reset-environment-skummet.sh```

10. Import /home/developer/sneer/android/build.gradle

11. Run it on your device or on Genymotion
