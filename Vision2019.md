# Vision for FRC 2019: Destination Deep Space

## Description

This is the first year our team has used a vision system to control the robot in autonomous. While our system may not be the perfect system, this is one way of accomplishing this.

### Parts

There are a few parts to this vision system. We used a Rock64 as our vision processor. Our vision code is written in python and we use MQTT as our transmission protocol for the data. The Rock64 runs both the vision code and the MQTT broker through the use for docker containers. For those who do not know what docker is, watch [this video](https://www.youtube.com/watch?v=dz5_lsWlfTU). Both the code for the vision processing and the code that runs on the roborio use the same MQTT client called Eclipse PAHO. The installation of this will explained below