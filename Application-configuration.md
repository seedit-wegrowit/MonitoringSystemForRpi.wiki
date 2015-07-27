# Application configuration  

Internet connection is needed for these steps.  
You can do it from scratch following the steps below.   
Or you can pull the present git repro:

`pi@hostname $ git clone https://github.com/seedit-wegrowit/MonitoringSystemForRpi/`   

This will be usefull to have the    
+.profile,     
+the .vnc configuration,     
+the vncPi starting script, the .ssh folder created (you'll have to generate your own set of keys)     
+the transferK file for non interactive ssh on-going connections,     
+the project directories architecture.        


You'll still need to do the following steps:   

### Update and download the needed packages  
Don't update the kenel to the 4 version !!!!              
`Linux hostname 3.18.11+ #781 PREEMPT Tue Apr 21 18:02:18 BST 2015 armv6l GNU/Linux`      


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

Install the following libraries for python:   

`pi@hostname $ sudo easy_install apscheduler`   
`pi@hostname $ sudo easy_install requests`   
`pi@hostname $ sudo apt-get install python-rpi.gpio`   