1. [Install Genymotion](https://www.genymotion.com/) and create a virtual device with API 16+. Genymotion for Linux requires [VirtualBox](https://www.virtualbox.org/wiki/Linux_Downloads).

2. [Install Docker](http://docs.docker.com/linux/step_one/)

3. If you want to run docker without ```sudo```, make sure to create the docker group and add your user to it: ```sudo usermod -aG docker $USER```. Log out and log back in. This ensures your user is running with the correct permissions.

4. ```docker pull felipebueno/android-studio```

5. Then run the following command (you can copy and paste it):
```bash
xhost + \
set -x \
docker run -ti \
           --net=host \
           --name sneer-studio \
           --privileged \
           -e DISPLAY \
           -v /tmp/.X11-unix:/tmp/.X11-unix \
           felipebueno/android-studio \
           /bin/studio \
set +x \
xhost -
