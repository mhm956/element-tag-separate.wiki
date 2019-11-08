Run the following to setup the python environment for the Raspberry Pi.
```bash
# Make sure that python3.5 is installed
sudo apt install python3.5-dev python-picamera
## Needed for opencv
sudo apt-get install build-essential cmake pkg-config -y
sudo apt-get install libjpeg-dev libtiff5-dev libpng12-dev -y
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev -y
sudo apt-get install libxvidcore-dev libx264-dev -y
sudo apt-get install libgtk2.0-dev libgtk-3-dev -y
sudo apt-get install libatlas-base-dev gfortran -y
sudo apt-get install python3 python3-setuptools python3-dev -y
https://life2coding.com/install-opencv-3-4-0-python-3-raspberry-pi-3




sudo apt-get install libhdf5-dev libhdf5-serial-dev libhdf5-100
sudo apt-get install libqtgui4 libqtwebkit4 libqt4-test python3-pyqt5
sudo apt-get install libatlas-base-dev
(NOT INSTALLED) sudo apt-get install libjasper-dev
# Download the repository
git clone https://github.com/alamo-classes/element-tag-separate.git
# Create the virtul environment
python3.5 -m venv venv
# Activate the virutal environment
source venv/bin/activate
# Install the required python pip modules
pip3 install -r requirements.txt
```

setting up pi camera
1. raspi-config
    1. Enable SSH/VNC/Camera
    2. Reboot
    3. Test with raspistill -o test.jpeg
2. Git clone files (Put file link here)
3. Copy service file into systemctl directory
4. Enable service