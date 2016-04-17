This document is here to guide (almost) everyone to setup their EHR/Easymed server.

The core concept
==================
EHR/Easymed is a system that allows users to access patients' medical history, even in places where internet access is not available (You do need hardware for that though). The system consists of 2 sides: mobile apps and server software. 

## How does it work?
If internet access is available, the mobile apps can just go to the internet to access the medical record. But when it is not available/not stable enough/not fast enough, you can follow this guide to setup your own portable server to use it in those places.   

Imagine this: you are in a small town, origionally there are people from UPS/FedEx/etc to deliver mails for you guys, allowing you guys to communicate with people outside your small town. But one day, a horriable storm causes landslides, which block those companies to deliver mails and packages from and to your town. It is not forever, but in the meantime you guys still needs mails and packages to be deliver within the slum, and some of the citizens form a group to do that. You can call them, and they will deliver the mail and package to anywhere within this town. 

This is basically how this system works during offline mode: the server hardware set(local mailman) will enable different devices(citizens) to pass data from one to another, even when internet is not available. More specifically, your iOS/Android-powered devices connects to the server hardware set's Wi-Fi router, and it will communicate with the server to get the data it wants.


## Server software
The server software does a lot of processing and checking, but it's most important role is about security, so that you don't have to worry about patient's data got stolen. Fair warning, we are NOT saying that our system is secure or anything. What we are saying is that we have at least implemented the basic industry standard, so it would at least take a skilled hacker to know how to hack into this system.

## Mobile apps
The iOS and Android mobile apps is the gateway to the data. Just follow the instruction on the apps, and you should be good to go. You can get the apps in multiple ways:
### Android
1. Google Play Store (Coming soon)
2. Amazon Appstore (Coming soon)
3. Click here from your Android device and install

### iOS
1. Apple App Store (Coming soon)

## Server hardware set (SHS)
This set contains a bunch of electronics to work together, they include:

- Wireless router  

We suggest the TP-Link TL-WR840N. It is affordable yet powerful (look at those antennas!)

- Battery for Wireless router  
- Raspberry Pi 2/3 Model B  
- Battery for Raspberry Pi
- Ethernet Cable

We will explain how they work together below.  

![This is how you connect things together](http://s23.postimg.org/v321y11tl/How_to_connect.png)

## Mobile devices
i.e. smartphones and tablets with Wi-Fi capability
You will need to install the mobile app on your iOS/Android powered devices. The requirements are listed as below: 

For Android devices, we only support those running Android 4.0.3 or newer. If you want to check what version your device is, click [here](http://whatismyandroidversion.com) to see.   
For iOS devices, we only support those running iOS 9 or newer. Please refer to [the list on the right from wikipedia](https://en.wikipedia.org/wiki/IOS_9) on which device is competiable. Of course the device is compatible doesn't mean it is running that. Go check if it is runnin the latest version in `Settings>General>About` 

Hardware you'll need
=========================
## Must-have (in long term)
These are the hardwares you will need in the SHS:  
- Raspberry Pi (2 or 3) Model B  
  ![Raspberry Pi 3 Model B](http://cdni.wired.co.uk/1920x1280/a_c/25255898046_bf32f5aa51_k.jpg)  
> TL;DR: Raspbery Pi is basically a computer, and it will be running the server software. Get the Pi 2 or Pi 3.
    
   Raspberry Pi are a series of Single Board Computer (SBC) that are design to be hackable and affordable. Since they are computer (hence SBC), they have basically the same components as your modern smartphone. You will load a Operating System (e.g. Windows 7/8/10, Mac OS X) to the Pi. The  operating is call Raspbian (more specifically, Raspbian Jessie, but we wil talk about that later), and it will allow you to load our software on top of it.  
   
   Currently there are a 8 different models of Raspberry Pi, and theoretically it works on all of them. But due to a lot of reasons (see list below), we only suggest to use it on 2 of the models: Raspberry Pi 2 Model B and Raspberry Pi 3 Model B.  

| Device                      | Suggest | Tested | Reason                                                                                                                                                         |
|-----------------------------|---------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Raspberry Pi Model A        | ❌       | ❌      | Slow and lack ports                                                                                                                                            |
| Raspberry Pi Model A+       | ❌       | ❌      | Slow and lack ports                                                                                                                                            |
| Raspberry Pi Compute Module | ❌       | ❌      | No ports, bad performance and only can be purchased in batches of 100                                                                                          |
| Raspberry Pi Zero           | ❌       | ❌      | It is super cheap, but it is A) super hard to get, B) perform not as good as 2 and 3, and C) it lacks so many ports that it may cost even more then the 2 or 3 |
| Raspberry Pi Model B        | ❌       | ❌      | Slow and lack ports                                                                                                                                            |
| Raspberry Pi Model B+       | ❌       | ❌      | Comparatively slow. If you are really trying to save any dollar you have, you can consider this one. (USD$25 vs USD$35 of 2 and 3)                             |
| Raspberry Pi 2 Model B      | ✅       | ✅      | Comparatively good performance, have all that ports we need                                                                                                    |
| Raspberry Pi 3 Model B      | ✅       | ❌      | It is so new that we just got one. It should deliver the best performance among all these devices.                                            |

- Power Supply for Raspberry Pi
    - Please check the Raspberry Pi Foundation for the specification
- Micro SDHC/SDXC Card  
   - At least 8GB
   - If you user 64GB+ card (i.e. micro SDXC), setting up through NOOBS will be more complicated. (paste tutorial to both just command line and NOOBS here)
- Ethernet cable (RJ-45) or Wi-Fi dongle
    - Cat5 is enough (All RPi to date only have 10/100 port)
    - Not all Wi-Fi dongle works. Check with your vender to ensure compatibility. (http://elinux.org/RPi_USB_Wi-Fi_Adapters)
- Router w/ Wi-Fi capability

## Must-have (for setup)

These are the hardware you will need to setup the SHS 

1. Monitor with HDMI
-  USB keyboard
-  USB mouse
- Another computer
- MicroSDHC Card reader

## Optional Hardware
1. Case for Raspberry Pi

<!--Heroku guide
==================================
## 1. Get a Heroku account
## 2. Create a new app
## 3. Add PostgreSQL
-->
<!--
Raspberry Pi Step-by-step guide A
==================================
`TODO`   
We have created a image of a clean Portable Server. You can simple clone the data into your choice of memory card and get everything up and running in no time  
https://www.raspberrypi.org/documentation/linux/filesystem/backup.md

You will still need to setup 2 things: `config.json` and RTC. Please see step ? and ? for the 2 guide respectively.

Raspberry Pi Step-by-step guide B
==================================
-->

Raspberry Pi Step-by-step guide
==================================

## 1. Operating System Installation

   Since Raspberry Pi basically a computer, it will need an Operating System to make it up and running. In your day to day computer, it would be Windows or Mac OS X. But this guy runs a specific OS called "Raspbian", and here's how you can download and install it into your memory card:
   https://www.raspberrypi.org/downloads/raspbian/
   https://www.raspberrypi.org/documentation/installation/installing-images/mac.md
   
   You can also user NOOBS to install Raspbian Jessie to your Raspberry Pi:

## 2. Startup your newly installed Raspberry Pi

   1. Plug in MicroSDHC card to the Raspberry Pi
   2. Plug in Keyboard, mouse (and Wi-Fi dongle/ethernet cable)
   3. Plug in power  
      It will power on the moment it got power 
   4. You are good to go!
      Feel free to explore a bit, such as type `startx` to enter the desktop environment.    

## 3. Initial setups
  1. After a minute or 2 of lines of things flying across the screen, login with username `pi` and password `raspberry`
  2. Change configurations (`sudo raspi-config`)   
     Type this into the screen:  
         `sudo raspi-config`
     A blue-ish screen will show up, with dozens of options. This allows you to configure the basics of the Pi. Click [here](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) to learn more. Now please do the following: 
       2. Enable SSH  
       4. Expand storage
       7. Change keyboard layout
       8. Change Timezone  
       3. Disable Overscan if needed  
       5. Overclock if wanted  
       6. Raname if wanted  
     If you are using Raspbian Jessie (not Lite), you can use the GUI version of the program and do the same task.
     (Insert screenshot here) 
       
  3. Wi-Fi if needed  
  Setting up the server software requires internet access. If you only have access to Wi-Fi, you can get a Wi-Fi dongle for Raspberry Pi 2 Model B. Wi-Fi has been built in for Raspbery Pi 3 Model B.  
  https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md  
  You can also set it up through the desktop environment (GUI). Once the RPi detects the Wi-Fi dongle, on the top right corner you will see the icon, and left clicking it will allows you to see a list of Wi-Fi routers available(SSID). Clicking the Wi-Fi hotspot you are using, and enter the password.
  <!--(insert screenshot here)-->
  [Tutorial from Raspberry Pi Foundation](https://www.raspberrypi.org/documentation/configuration/wireless/)
  
  5. Fix IP  
   In order to ensure the mobile app can find the SHS, please follow [this guideline](https://linuxtechie.wordpress.com/2014/08/23/setting-up-raspberry-pi-with-wifi-and-a-static-ip-on-a-hidden-ssid/) on how to give it a fix IP (like a home address, and the SHS will never move to another house).
       
  6. setup clock  
     1. Insert the RTC into the raspberry pi (like [this](http://ecx.images-amazon.com/images/I/61XtSzFMn3L._SY355_.jpg))  
     2. `sudo nano /boot/config.txt` and add `dtoverlay=i2c-rtc,ds3231`
<!--     3. ???-->
     4. set correct time to device be `sudo date -s "3 Nov 2013 10:18:00"` (Change to your date and time)
     5. Set RTC to match with system clock with `sudo hwclock -w`

<!-- http://busybox.net/downloads/BusyBox.html#hwclock .
       http://feilipu.me/2014/12/21/ds3231-for-raspberry-pi/  
       http://www.drewkeller.com/blog/adding-hardware-clock-raspberry-pi-ds3231  
       https://www.raspberrypi.org/documentation/configuration/config-txt.md  
       http://www.patthoyts.tk/blog/using-a-ds3231-rtc-with-the-raspberry-pi-2.html  
       [Not sure if this one is correct] https://nicegear.co.nz/blog/using-an-i2c-real-time-clock-rtc-with-a-raspberry-pi/  -->
	
## 4. Update Raspbian Jessie
	
``` bash
sudo apt-get update
sudo apt-get upgrade
```
This process could take a really long time. Avoid doing this in places with slow internet access if possible. It took me like 3 hours to finish this in Cambodia 😑 #nohardfeeling

## 5. Install things to run the server app
  1. Git  
       ``` bash
       sudo apt-get install git
       ```
  2. Postgres  
    1. Install it  
        Open Terminal and enter this:
        ``` bash
        sudo apt-get install postgresql-9.4
        ```
        wait a while and you will have PostgreSQL ready
    2. Enable connecting from other computers  
        Still in the terminal, type   
        ``` bash
        $ iptables -A INPUT -i eth0 -p tcp --dport 22 -m state --state NEW, ESTABLISHED -j ACCEPT  
        $ iptables -A OUTPUT -o eth0 -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT  
        $ iptables -A OUTPUT -o eth0 -p tcp --dport 22 -m state --state NEW, ESTABLISHED -j ACCEPT  
        $ iptables -A INPUT -i eth0 -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT  
        ```
        This will enable other computer to access the PostgreSQL, which will be useful for the next step of setup
    3. Enable connection to PG crom other computers
        ``` bash
            sudo -u postgres psql
        ```
        It means sign it to the postgresql software as user "postgres".
        
        `SHOW hba_file;` >>get the path of hba_file.conf
        
        `\q` to exit pgsql command line
        
        still in termain, `sudo nano {the path you just get}`, and you will see a text editor. Append the following to the end of the file: 
        ``` bash
        host all all 0.0.0.0/0 trust
        host all all 192.168.0.0/24 trust
        ``` 
        (Actually I don't know which one works so I just type both, and it works)
        
        To save the file, Ctrl + X >> Enter (save as same file name) >> Y (confirm overwrite)
        
        Afterwards, do this:
        ``` bash
        sudo nano postgresql.conf
        ```
        and find a line starts with `#listen_addresses='localhost'` (or already have no `#` in the front), and do 2 things
        1. remove the `#`
        2. change `localhost` (or some other text) to `*`
        
        Save (same as above)
        
        Finally, use `sudo invoke-rc.d postgresql restart` to restart pgsql
    
    4. Create user and database  
        Firstly, for Mac OS X, download Postico from [here](https://eggerapps.at/postico/). Postico is a comparatively user-friendly software to access the database. WHile it is downloading, you can go back to Raspberry Pi to setup users in PG. You can spend USD$40 to buy it, but the free version is more than enough. It has all the features, just have a little popup everytime before you shut it down to encourage you do buy it.
        For Windows, (TBC).
        
        1. `sudo -u postgres psql`  
            Login to the PG
        2. `create user sight createdb createuser password 'sight';`  
            Create a user call "sight" with the password "sight"
        3. `create database sight owner sight;`  
            Create a database call "sight"  
            
        `\q` to leave the PG terminal
         
    5. Initial the database
        - Postico
            1. Click the `New Favourite` on the bottom left
            2. Enter host as the (static IP of RPi)
            3. username, password and database are all "sight" (see above)
            4. port is 5432
            5. Connect. If you see popup requesting SSL/certificate/whatever, just hit yes
            6. You are now in the database
            7. Go to `SQL Query` on the Top left
            8. Select the easymed_2_0_0.sql and execute it
            
        - (Whatever is available on Windows/Linux)
        
        Congradulations! The database setup is finished!
  3. Node.js & npm
     Just follow [This page](https://github.com/nodesource/distributions#installation-instructions). In case the page got taken down, here's the important part:  
     (Remember to add `sudo` before everything!)
     ``` bash
     curl -sL https://deb.nodesource.com/setup_5.x | bash -
     apt-get install -y nodejs
     ```
     
     will loook like
     
     ``` bash
     sudo curl -sL https://deb.nodesource.com/setup_5.x | sudo bash -
     sudo apt-get install -y nodejs
     ```
     Afterwards you can use these two lines of codes to make sure both node.js and npm have been installed correctly. 
     ``` bash
     node -v
     npm -v
     ``` 
     It will be very obvious when it fails. You can also try to reboot the RPi to try again by
     ``` bash
     sudo reboot
     ```
     or just click the button <!--(insert screenshot here)-->
     
  4. forever (globally)  
	`sudo npm install -g forever`  

## 6. Download and setup the server app
``` bash
git clone			   #it will run for a while
```

After that you will need to modify it a little bit to fit your need. Open the folder and you will find a `config_template.json`. You will need to setup this file to suit your organization. 

```json
{
  "cloud_pgsql_connection_string": "postgres://username:passowrd@host",
  "local_pgsql_connection_string": "postgres://host/sight",
  "cloud_api_host": "url",
  "local_api_host": "url",
  "on_the_cloud": true,
  "android_app_versionCode": 12,
  "cloudinary": {
    "cloud_name": "something",
    "api_key": "something",
    "api_secret": "something"
  }
}
```

Here's what you need to put for each item:

| key                             | example                                                                  | remark                                               |
|---------------------------------|--------------------------------------------------------------------------|------------------------------------------------------|
| `cloud_pgsql_connection_string` | `"postgres://username:password@sth.aws.com:5432/database_name?ssl=true"` | copy from your heroku config                         |
| `local_pgsql_connection_string` | `"postgres://localhost/sight"`                                           | if you follow this guide you don't need to edit this |
| `cloud_api_host`                | `"https://some_api.herokuapp.com"`                                       | i.e. your heroku url                                 |
| `local_api_host`                | `"http://localhost:3000/"`                                               | if you follow this guide you don't need to edit this |
| `on_the_cloud`                  | `true`                                                                   | true for cloud, or false for RPi                     |
| `android_app_versionCode`       | `11`                                                                     | You don't need to edit this.                         |
| `cloud_name`                    | `"something"`                                                            | copy from your cloudinary config                     |
| `api_key`                       | `"something"`                                                            | copy from your cloudinary config                     |
| `api_secret`                    | `"something"`                                                            | copy from your cloudinary config                     |

After you have finish setting up the file, rename it to `config.json`. Then you can use the following line to initiate the software:

``` bash
sudo npm install        #it will run for quite a while
``` 

## 7. Startup script
   Now you are going to ensure the program will automatically get started when you turn on the RPi. To do that, follow the steps below:

   ``` bash
   sudo nano /etc/inittab
   ```
   scroll to `1:2345:respawn:/sbin/getty 115200 tty1`, and change it to `#1:2345:respawn:/sbin/getty 115200 tty1`. After that, add `1:2345:respawn:/bin/login -f pi tty1 </dev/tty1 >/dev/tty1 2>&1` right after that line. 
   
   Afterwards, edit a file call `.bashrc` by
   ``` bash
   sudo nano ~/.bashrc
   ```
   Finally, add these few lines to the end of the file:
   ``` bash
   cd
   cd ehr-server/
   npm start
   ```

## 9. Try it!
   Congradulations! You have finished the whole setup! You can now try to see if everything works.
   
   1. Can you connect to the Wi-Fi of the 

## 8. Create mirror of SD card
   If you want to make a complete backup of the system (not just the data, but the software, configuration, everything), you can make a mirror image of the micro SD card. Click [here](https://www.raspberrypi.org/documentation/linux/filesystem/backup.md) for the official guide on how that works and how to do it. Go to the "SD Card Image" section on the bottom of the page.
    
Optional things you can do
====================

1. USB Tethering from Android

   If you don't have Wi-Fi dongle nor Ethernet, you can use your phone's USB Tethering to get most things done.  
   https://xsatria.wordpress.com/2013/07/09/usb-tethering-from-android-to-raspberry-pi/  
   As long as your Android device have internet access (Wi-Fi, Mobile Data, Bluetooth or even ethernet), you will be able to give your Raspberry Pi internet access. 
   
## Source
- http://raspberrypi.stackexchange.com/questions/8658/can-i-install-git-on-raspbian
- https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=59960
- https://www.raspberrypi.org/documentation/linux/filesystem/backup.md