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
The Raspi-config graphic window will appear.  
+expand your system  
+enable the Picamera  
+enable ssh  
+change the hostname and locals if you wish to   

Exit and reboot.   

### First logging   

You'll see a login prompt.  
Login as pi with the default password: "raspberry".    

### Pre-settings
Before connecting remotely, you'll have to do the following:   


+enable root user:   
`pi@hostname $ sudo passwd root`  
Choose your root password.  
+copy the wpa_supplicant.conf from the /boot partition to your /etc/wpa_supplicant/ folder   
`pi@hostname $ sudo cp /boot/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf`  
+edit the hostname file to change your hostname   
`pi@hostname $ sudo vi /etc/hostname`   
+edit the hosts file with your own hostname:   
`pi@hostname $ sudo vi /etc/hosts`   


At this stage, the RPI is set up to connect remotely on it via a hotspot created by an Android phone.  
For more details about creating a hotspot with Android check the corresponding section of this wiki.  
Halt the raspberry pi by typing:   
`pi@hostname $ sudo halt`   
 
Unplug the keyboard and the screen. Plug you USB dongle. Activate the hotspot on your phone and boot the RPI.  
  

## Application configuration  

Internet connection is needed for these steps.  


### Update and download the needed packages  


`pi@hostname $ sudo apt-get update && sudo apt-get upgrade`   
`pi@hostname $ sudo apt-get install -y build-essential python-dev git`


### Sensor settings    

Make proper directories:    


`pi@hostname $ mkdir projects sources`  
`pi@hostname $ mkdir ~/projects/cameraIrLed ~/projects/humTempScript  ~/projects/maintenanceScripts`

Go to your sources directory:  
`pi@hostname $ cd sources`  
Clone the Adafruit_Python_DHT:   
`pi@hostname $ git clone https://github.com/adafruit/Adafruit_Python_DHT.git`  


Go to the created directory:   
`pi@hostname $ cd ~/sources/Adafruit_Python_DHT`   
`pi@hostname $ sudo python setup.py install`     


Clone the spidev directory:   
`pi@hostname $  cd ~/sources`   
`pi@hostname $  git clone https://github.com/Gadgetoid/py-spidev/`   
`pi@hostname $  cd py_spidev`   
`pi@hostname $ sudo make install`   

Install the following librairies for python:   

`pi@hostname $ sudo easy_install apscheduler`   
`pi@hostname $ sudo easy_install requests`   
`pi@hostname $ sudo apt-get install python-rpi.gpio`   


