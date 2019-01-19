# Vision Container

Next for the Rock64 is to add the vision code. Our vision code for this season is hosted in our [Vision2019](https://github.com/greenwichrobotics/Vision2019.git) repo. Clone this repo to the rock64 and cd into it. From there, run this command:
```
$ docker run -d --restart=always --device=/dev/video0:/dev/video0 -v $(pwd):/app greenwichrobotics/vision2019 python ./tracking.py
```

Here is an explanation of the above command:

- `docker run` creates a new container
- `-d` runs the container in the background
- `--restart=always` starts the container on boot and also restarts the container if the code crashes
- `--device=/dev/video0:/dev/video0` binds the webcam to the container. without this, the docker container cannot see the webcam. Another webcam can be added by adding this flag again wit a different `/dev/video*`
- `greenwichrobotics/vision2019` is the the container image


## Some notes

Our Rock64 for some reason binded a single video camera to two video devices in the /dev/ folder. To see this, run:
```bash
$ v4l2-ctl --list-devices
```
 <!-- TODO: add output of command -->

It will show which devices your camera is mounted to.



<!-- greenwichrobotics/vision2019

Vision Code Container
uses image vision2019 (now) but will be greenwichrobotics/vision2019
docker run -d --restart=always --device=/dev/video0:/dev/video0 -v /path/to/vision2019/folder:/app  vision2019 python ./tracking.py
to view connected cameras use this command
v4l2-ctl --list-devices
it will be the first video device listed. If a second camera is connected it might look like /dev/video2, /dev/video3 - it would be video2 -->