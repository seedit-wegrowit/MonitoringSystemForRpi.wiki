# Folder description    

## This is the folder architecture.   
I will explain all files    
<b>     
+-rw-r--r-- 1 pi pi    8510 Jul 27 12:42 activity.log      
+-rw-r--r-- 1 pi pi      53 Jul 27 12:42 hostame-IP      
+-rw-r--r-- 1 pi pi       8 Jul 27 13:07 hostname      
+-rw-r--r-- 1 pi pi     259 Jul 27 13:07 hosts      
+-rw-r--r-- 1 pi pi    1638 Jul 27 13:07 humTempDaemon      
+-rw-r--r-- 1 pi pi   18047 Jul 27 12:42 LICENSE      
+-rw-r--r-- 1 pi pi    2077 Jul 27 13:07 .profile      
+drwxr-xr-x 5 pi pi    4096 Jul 27 12:42 projects      
+drwxr-xr-x 4 pi pi    4096 Jul 27 12:42 .python-eggs      
+-rw-r--r-- 1 pi pi    3167 Jul 27 13:07 README.md      
+drwxr-xr-x 3 pi pi    4096 Jul 27 12:42 sources      
+drwxr-xr-x 2 pi pi    4096 Jul 27 12:42 .ssh      
+-rw-r--r-- 1 pi pi     141 Jul 27 12:42 transferK      
+drwxr-xr-x 2 pi pi    4096 Jul 27 13:07 .vnc      
+-rw-r--r-- 1 pi pi     119 Jul 27 13:07 vncPi      
+-rw-r--r-- 1 pi pi     179 Jul 27 13:07 wpa_supplicant.conf      
</b>

<b>activity.log</b> is the logging log file. It stays on the RPI and indicated when were made the last connections to the RPI.    


<b>hostame-IP</b> is the logging file that is sent to the secondary sever. It indicates the external IP and the date.   


<b>hostname</b> is the hostname file to put in /etc/hostname after changing ower:group to root       


<b>hosts</b> is the hostname file to put in /etc/hostname after changing ower:group to root       


<b>humTempDaemon</b> is the deamon to start automatically the monitoring application. Check the corresponding section to have more explanations.     


<b>.profile</b> is loaded when user pi makes a connection to the RPI. It will start the ssh-agent and the vnc server.      


<b>projects</b> is where is located the monitoring application as well as the camera scripts and the maintenance scripts.     


<b>.python-eggs</b> contains the DHT driver from AdaFruit     


<b>sources</b> is where are to be downloaded the git repo needed for the system (Adafruit DHT sensor and the py-spidev)                


<b>.ssh</b> is where your ssh key are stored    


<b>transferK</b> is the script loaded with the .profile to enable ssh connection in non interactive mode. This file needs to be configured with you paraphrase.        


<b>.vnc</b> is where the session config are stored. By default ldxe is used as GUI.    

    
<b>wpa_supplicant.conf</b> is to be copied to /etc/wpa_supplicant/ fter changing ower:group to root     


## application folder
<b>
+cameraIrLed    
+humTempScript    
+maintenanceScripts     
</b>


<b>-cameraIrLed</b> contains the scripts to periodically take pictures. I can be set up via a cron or vi python appshceduler. You secondary server configuration has to be edited in those files.         
Files are the following, naming indicated the use:      
<b>+pictures</b> (folder where pics are stored)      
<b>+takePictureForCron </b>    
<b>+takePictureWithScheduler </b>    



<b>-humTempScript</b> contains the scripts to read the sensors measurements, also the logs files to be sent to the secondary server. Files are the following:     
<b>-humTempToJson.py</b>     
<b>-Measurements</b>      
<b>-sensorValues</b>    

<b>humTempToJson.py</b> is the main script  here. It's loaded by the humTempDeamon More explanation will be give in corresponding part.     
<b>Measurements</b> and <b>sensorValues</b> are the folders where the logs are stored.      


<b>+maintenanceScripts</b> is where the maintenantce scripts are stored. It contains:     
<b>+deployScript</b>      
<b>+logTarCopyToServer</b>         
<b>+remoteConnection </b>       


<b>deployScript</b> is to deploy new software on a local network to other RPI      


<b>logTarCopyToServer</b> is to tar the log files from the ~/projects/humTempScript/sensorValues to the ~/projects/humTempScript/Measurements and send them to the secondary server. Some ssh configuration is needed there.  

       
<b>remoteConnection</b> is used to copy the hostname-IP file to the secondary server and enable the reverse ssh tunnel from the secondary server. Then from the secondary server you can connect to you RPI with the following command:      
`ssh pi@localhost -p xxxx`      
Some ssh configuration is needed there.      



