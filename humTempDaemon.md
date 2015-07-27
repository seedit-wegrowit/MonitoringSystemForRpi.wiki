#humTempDaemon

Copy the file to your /etc/init.d/ folder. Change the ownership to root:root and chmod +x.      

Then update the rc.updates as root:      

`root@localhost# update-rc.d humTempDaemon defaults`      


You'll be then able to check the status, stop and start the deamons with the following commands:      
`root@localhost# service humTempDaemon status`       
`root@localhost# service humTempDaemon start`       
`root@localhost# service humTempDaemon stop`     


The script will be loaded at start up.      
Try to run the humTempToJson.py script by itself first in case you have some bugs...     
remember the humTempToJson.py has to be ran as root.         