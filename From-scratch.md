# From scratch

## Get the OS  

Go to   
[Raspbian download latest version](http://downloads.raspberrypi.org/raspbian_latest)  

Download the distri:  

+Release date: 2015-05-05  
+Default login: pi / raspberry  
+Kernel version: 3.18  

### Create your SD card partition
Copy distri on your SD card using Win32DiskImager for example.  
It can be downloaded here:  
[Win 32 Disk Imager](http://sourceforge.net/projects/win32diskimager/)  

Once it's finished, mount the SD card from windows.  
This will give you access to the future /boot partition of your RPI.  
Copy the wpa_supplicant.conf file there.  

### Boot the PI
Insert the SD card in your Raspberry pi and power it on with a keyboard and a screen plugged to it.  
You'll see a login prompt.  
Login as pi with the default password: "raspberry".    

### Pre-settings
Before connecting remotely, you'll have to edit the following files:  




Add the wpaconfig file on the sd from windows.

rpi-config: expand system, change hostaname, change apssword.

log, enable root password, copy the wpa file to /etc/wpa...

sudo apt-get update && sudo pat-get upgrade
sudo apt-get install -y build-essential python-dev git
------ Sensor settings -----
git clone https://github.com/adafruit/Adafruit_Python_DHT.git  
sudo python setup.py install
make proper directories: 
mkdir -p /home/pi/projects/temp-and-humidity  
mkdir -p /home/pi/projects/temp-and-humidity/sensor-values 

sudo easy_install apscheduler
sudo easy_install requests
sudo apt-get install python-rpi.gpio