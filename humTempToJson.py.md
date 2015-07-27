# humTempToJson.py

I will explain the code here.
This script has to be ran as root.     


<b>Lines 1 to 6:</b> import needed librairies      
<b>Lines 8 to 27:</b> set all the needed variables      
<b>Lines 29 to 32 :</b> open serial port      
<b>Lines 34 to 43:</b> Function to retrieve mesurements from the MCP3008. The values of all 7 input are loaded to an array. The values of the array are used in the loop (bottom of the file).       
<b>Lines 46 to 49:</b> Function to get the MAC adress of the wlan device       
<b>Lines 55 to 58:</b> Function to get the current date and save it in the todayDate variable>    
<b>Lines 61 to 66:</b> Fuctnion to check the date has changed.    
<b>Lines 70 to 74:</b> Fuction to erase data of the buffer is case the internet connection is lost (avoid memory leak).     
<b>Lines 77 to 89:</b> Function to write the measurements from the buffer to the file located in ~/projects/humTempScript/sensorValues named with the hostname and date.    
<b>Lines 92 to 96:</b> Function to callback with the appscheduller the send_json function.      
<b>Lines 99 to 106:</b> Function to send every "sec_between_log_entries" the json string to the server. By default it's every 15 minutes.     
<b>Lines 108 to 115:</b> Function to create the Json string. Edit if you want to add more sensors or other data. Format is straight forward.      
<b>Lines 118 to 122:</b> Ingore the first 10 reading of the DHT sensor at startup.      
<b>Lines 125 to 132:</b> Create the interval timers.     
<b>Lines 137 to 138:</b> Set date and enable logging (usefull for the appscheduler).     
<b>Lines 139 to 151:</b> Loop of the funtion. It will be ran every minute.     

The DHT reading are got with :
`hum, temp = Adafruit_DHT.read_retry(sensor, pin`      



The MPC3008 readings are got with:
`getAdc()`


MPC3008 sensor reading are availlable throught this array:
`d['sensor0']`      
`d['sensor1']`      
`d['sensor2']`      
Up to 7.      



After the readings are converted as string and rounded is needed.     
The function add_DataSet is called to concatenate the Json strings.     
`add_DataSet(uid, mac, date, temp, hum, soil)`      
