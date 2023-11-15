Updating to extended framework (version 4)

With the introduction to version 4, I have upgraded the plugin to the Domoticz Extended Framework. As a consequence, new devices will be created tha tdo not contain the historic data. This can be prevented however by following these steps to manually move the device definition to the new structure. So follow the below steps carefully!

Start by installing sqllite if not already installed:  
`sudo apt-get install sqlite3`

Then, make a backup of the Domoticz database:  
`cd /home/pi/domoticz  
    cp domoticz.db domoticz_<date>.bak   
`

then, we're going to export the device defintion table to an csv file:  
`
    sudo systemctl stop domoticz.service  
    sqlite3 domoticz.db  
    .mode csv  
    .separator ";"  
    .headers on  
    .output devicedata.csv    
    select * from DeviceStatus;  
    .quit  
`
