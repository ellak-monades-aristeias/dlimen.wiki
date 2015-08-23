Instructions to install and configure the OS and required applications on a Raspberry Pi 2 (Model B)

* [Installing Ubuntu 14.04 server](#installing-ubuntu-1404-server-on-raspberry-pi-2)
* [Installing Docker 1.7.1](#installing-docker-171-on-raspberry-pi-2-running-ubuntu-1404-server)

## Installing Ubuntu 14.04 server on Raspberry Pi 2
1. The image that will be used was created by Ryan Finnie (http://www.finnie.org/) and is not an official Ubuntu image. Download the image from the following link:
 [Ubuntu 14.04 image for Raspberry Pi 2](http://www.finnie.org/software/raspberrypi/2015-04-06-ubuntu-trusty.zip)  


2. Install the Operating System image to the micro-SD card that will be used by the Raspberry Pi 2. Depending on your environment choose one of the following methods:

 [Install using Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)  
 [Install using Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)  
 [Install using MacOS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)  


3. Place the micro-SD card in the appropriate slot of the board and boot for the first time using the following credentials:
  username: _ubuntu_  
  password: _ubuntu_  
Do not forget to chenge the password, or (even better) create a new sudoer user and remove the old one.

4. To set up the time, instal the NTP client using the following command:
  ```
  sudo apt-get install ntp
  ```
Then you can add the NTP server of your choice by editing the file _/etc/ntp.conf_ and adding one NTP server for each new line. After editing the file, reload the ntpd daemon with:
  ```
  sudo service ntp reload
  ```
 * OPTIONAL: You can change the Timezone (initially it is set to UTC) using the following command
  ```
  sudo dpkg-reconfigure tzdata
  ```

5. Install the Openssh server with the following command:
  ```
  sudo apt-get install openssh-server
  ```

6. Expand the available disk space of the micro-SD card. Initially, the image is set to occupy 4GB of the micro-SD card. If you want to expand the partition size, follow these instructions:
  ```
  sudo fdisk /dev/mmcblk0
  ```
and in the following promts, choose:
  1. d _-delete partition-_    
  2. 2  
  3. n _-create new partition-_  
  4. p _-make it primary-_  
  5. 2  
  6. Hit Enter for the two following steps  
  7. w _-to save the changes-_  

  Then reboot the RPi, and when it has booted again, complete the process using the following:
  ```
  sudo shutdown -r now
  sudo resize2fs /dev/mmcblk0p2
  ```

7. _TODO_ Adding SWAP space
Lorem ipsum.....  

## Installing Docker 1.7.1 on Raspberry Pi 2 running Ubuntu 14.04 server

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.