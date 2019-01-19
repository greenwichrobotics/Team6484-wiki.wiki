# Adding MQTT broker

Since our vision system uses MQTT, we need to add a MQTT broker somewhere. We are using a docker container to do this.

First, a few folders need to be made:

```bash
$ mkdir -p /mosquitto/conf/
$ mkdir -p /mosquitto/data/
$ mkdir -p /mosquitto/log/
```

A config file also needs to be created:

```bash
$ echo `persistence true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log` >> /mosquitto/conf/mosquitto.conf
```

Now to create the Docker container:

```bash
$ docker run -d --restart=always  -p 1883:1883 -p 9001:9001 -v /mosquitto/config/mosquitto.conf:/mosquitto/config/mosquitto.conf -v /mosquitto/data -v /mosquitto/log eclipse-mosquitto
```

Here is an explanation of the above command:

- `docker run` creates a new container
- `-d` runs the container in the background
- `--restart=always` starts the container on boot and also restarts the container if the code crashes
- ` -p 1883:1883 -p 9001:9001` binds ports 1882 and 9001 on the host to the same ports in the container. to change the host port, use this format: host_port:container_port
- `-v /mosquitto/config/mosquitto.conf:/mosquitto/config/mosquitto.conf -v /mosquitto/data -v /mosquitto/log` attaches these folders to the container
- ` eclipse-mosquitto` is the the container image

Now the container is running and you have an MQTT broker
