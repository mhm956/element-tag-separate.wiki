# Enable the camera and SSH
In the terminal run the following commands:
```bash
sudo apt update && sudo apt upgrade
sudo raspi-config
```
1. Once in the configuration GUI, you will need to enable the SSH and Camera settings under the "Interface" Tab. Note that
you would like to use VNC in the future to control the Raspberry Pi remotely, you will need to enable
the VNC as well from this screen.
2. Reboot the Raspberry Pi. The settings should now be enabled.
3. To test that the camera is enabled, run the following command:
```bash
raspistill -o image.jpg
```

Enable as a linux kernel module
```bash
sudo modprobe bcm2835-v4l2
sudo vim /etc/modules
```
* Place the following line at the bottom of the file
    * bcm2835-v4l2
* Reboot the raspberry pi
---
## Install the Raspberry Pi Webcam Server (Not Used)
* Note the following was not used due to its low frame rate and resolution
```bash
# Install the prequisite packages
sudo apt-get install libjpeg-dev gettext libmicrohttpd-dev libavformat-dev libavcodec-dev libavutil-dev libswscale-dev libavdevice-dev libwebp-dev mysql-common libmariadbclient18 libpq5
# Install Motion
sudo wget https://github.com/Motion-Project/motion/releases/download/release-4.2.1/pi_stretch_motion_4.2.1-1_armhf.deb
sudo dpkg -i pi_stretch_motion_4.2.1-1_armhf.deb
```
### Change the configurations
```bash
sudo vim /etc/motion/motion.conf
```
* Change the following settings:
    * daemon on --> daemon off
    * stream_localhost on --> stream_localhost off
```bash
sudo vim /etc/defaut/motion
```
* Change the following setting:
    * start_motion_daemon=no --> start_motion_daemon=yes
    
### Additional Steps to get Raspberry Pi camera to work with Motion


### Start/Stop the service
```bash
# Start the service
sudo service motion start
# Stop the service (when you are done)
sudo service motion stop
```
After starting the service you should be able to view the server at <IP_of_PI>:8081

### Speeding up the framerate
Edit the configuration file again:
```bash
sudo vim /etc/motion/motion.conf 
```