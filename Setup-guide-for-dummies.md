# Setup guide for dummies

TODO write a tutorial for people who knows little to nothing about programming
TODO connect to LEDs and buttons

## Hardware you'll need
### Must-have (in long term)
1. Raspberry Pi
- Power Supply
- Micro SD(HC) Card

### Must-have (for setup)
1. Monitor with HDMI
-  USB keyboard
-  USB mouse
- Another computer
- MicroSDHC Card reader

### Optional Hardware
1. Case for Raspberry Pi

## Step-by-step guide A
We have created a image of a clean Portable Server. You can simple clone the data into your choice of memory card and get everything up and running in no time

https://www.raspberrypi.org/documentation/linux/filesystem/backup.md

## Step-by-step guide B 

### 1. Operating System Installation

   Since Raspberry Pi basically a computer, it will need an Operating System to make it up and running. In your day to day computer, it would be Windows or Mac OS X. But this guy runs a specific OS called "Raspbian", and here's how you can download and install it into your memory card:
   
   https://www.raspberrypi.org/downloads/raspbian/
   https://www.raspberrypi.org/documentation/installation/installing-images/mac.md

### 2. Startup your newly installed Raspberry Pi

   To start `TODO` 

### 3. Initial setups
  2. Change configurations (`sudo raspi-config`)
  
       https://www.raspberrypi.org/documentation/configuration/raspi-config.md  
       Enable SSH  
       Disable Overscan if needed  
       Expand storage  
       Overclock if wanted  
       Raname if wanted  
       Change keyboard layout
       Change Timezone
       
  3. Wi-Fi if needed
  
	   https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md
  5. Fix IP
  
	   https://linuxtechie.wordpress.com/2014/08/23/setting-up-raspberry-pi-with-wifi-and-a-static-ip-on-a-hidden-ssid/  
       from now on, everything can be done though ssh in another computer
  6. setup clock  
     1. Insert the RTC into the raspberry pi (like [this](http://ecx.images-amazon.com/images/I/61XtSzFMn3L._SY355_.jpg))  
     2. `sudo nano /boot/config.txt` and add `dtoverlay=i2c-rtc,ds3231`
     3. ???
     4. set correct time to device be `sudo date -s "3 Nov 2013 10:18:00"` (Change to your date and time)
     5. Set RTC to match with system clock with `sudo hwclock -w`


		http://busybox.net/downloads/BusyBox.html#hwclock .
       http://feilipu.me/2014/12/21/ds3231-for-raspberry-pi/  
       http://www.drewkeller.com/blog/adding-hardware-clock-raspberry-pi-ds3231  
       https://www.raspberrypi.org/documentation/configuration/config-txt.md  
       http://www.patthoyts.tk/blog/using-a-ds3231-rtc-with-the-raspberry-pi-2.html  
       [Not sure if this one is correct] https://nicegear.co.nz/blog/using-an-i2c-real-time-clock-rtc-with-a-raspberry-pi/  
	
### 4. Update Raspbian Jessie
	
```
sudo apt-get update
sudo apt-get upgrade
```

### 5. Install things to run the server app
  1. Git  
	   http://raspberrypi.stackexchange.com/questions/8658/can-i-install-git-on-raspbian
  2. Postgres  
       http://c-mobberley.com/wordpress/2013/10/18/raspberry-pi-installation-of-postgresql-its-simple/  
	   create superuser pi  
         http://stackoverflow.com/a/18708583/2384934
  3. Node.js

    Verison (that we have tested and works):  
      node.js: 5.2  
      npm:     3.5.2  
               
 ```
  wget https://nodejs.org/dist/v4.0.0/node-v4.0.0-linux-armv7l.tar.gz
  tar -xvf node-v4.0.0-linux-armv7l.tar.gz
  cd node-v4.0.0-linux-armv7l
  sudo cp -R * /usr/local/
  ```
  Update npm: `sudo npm install npm -g`

  4. npm
  4. forever (global)  
	`sudo npm install -g forever`  
        http://stackoverflow.com/questions/27273993/nodejs-forever-how-to-run-my-npm-application

### 6. Download and setup the server app
```
git clone			   //it will run for a while
sudo npm install        //it will run for quite a while
npm start
```

### 7. Startup script

   https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=59960
```
cd
cd ehr-server/
npm start
```

### 8. Create mirror of SD card
   https://www.raspberrypi.org/documentation/linux/filesystem/backup.md
   Physically get the disk out
    
## Optional things you can do

1. USB Tethering

   If you don't have Wi-Fi dongle nor Ethernet, you can use your phone's USB Tethering to get most things done.  
   https://xsatria.wordpress.com/2013/07/09/usb-tethering-from-android-to-raspberry-pi/