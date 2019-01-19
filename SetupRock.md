# Setup Rock64
The first task is to setup the Rock64 with everything we need. Lets begin by downloading and flashing Armbian to an sdcard. Instructions for that can be found [here.](http://wiki.pine64.org/index.php/ROCK64_Software_Release#Armbian_Ubuntu_18.04_Bionic_Desktop_.5BmicroSD_.2F_eMMC_Boot.5D_.5B5.65.5D)

After you run through the initial setup, Armbian needs to have docker installed. Run the following command in an ssh terminal to install docker: 
```bash
$ curl -sSL https://get.docker.com | sh
```
To test docker out, run the following command:
```bash
$ docker run hello-world
   
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/

```
