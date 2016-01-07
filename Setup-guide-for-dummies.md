# Setup guide for dummies

TODO write a tutorial for people who knows little to nothing about programming
TODO connect to LEDs and buttons

## Hardware you'll need
### Must-have (in long term)
1. Raspberry Pi
- Power Supply
- Micro SDHC Card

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
  1. Change keyboard layout
  
       http://raspberrypi.stackexchange.com/questions/10060/raspbian-keyboard-layout
  2. raspi-config
  
       https://www.raspberrypi.org/documentation/configuration/raspi-config.md  
       Enable SSH  
       Disable Overscan if needed  
       Expand storage  
       Overclock if wanted  
       Raname if wanted  
  3. Wi-Fi if needed
  
	   https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md
  4. RHC
  
	   https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/
  5. Fix IP
  
	   https://linuxtechie.wordpress.com/2014/08/23/setting-up-raspberry-pi-with-wifi-and-a-static-ip-on-a-hidden-ssid/  
       from now on, everything can be done though ssh in another computer
  6. setup clock
  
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
  3. Node.js + npm 
        Verison (that we have tested and works):
          node.js: 5.2
          npm:     3.5.2
  4. forever (global)  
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