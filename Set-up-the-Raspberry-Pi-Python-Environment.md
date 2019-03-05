Run the following to setup the python environment for the Raspberry Pi.
```bash
# Make sure that python3.5 is installed
sudo apt install python3.5-dev python-picamera
# Download the repository
git clone https://github.com/alamo-classes/element-tag-separate.git
# Create the virtul environment
python3.5 -m venv venv
# Activate the virutal environment
source venv/bin/activate
# Install the required python pip modules
pip3 install -r requirements.txt
```