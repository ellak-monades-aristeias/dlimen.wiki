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
  1. d _-delete the p2 partition-_    
  2. 2  
  3. n _-create again the partition-_  
  4. p _-make it primary-_  
  5. 2  
  6. Hit Enter to start from the same sector  
  7. Hit Enter to use the full microSD card as storage  
  8. w _-to save the changes-_  

  Then reboot the RPi, and when it has booted again, complete the process using the following:
  ```
  sudo shutdown -r now
  sudo resize2fs /dev/mmcblk0p2
  ```

7. _TODO_ Adding SWAP space
Lorem ipsum.....  

## Installing Docker on Raspberry Pi 2 running Ubuntu 14.04 server

At the time of writing, the supported Docker version for this OS is 1.0.1. So, in order to install it, we simply run the following commamnd:
  ```
  sudo apt-get install docker.io
  ```
To upgrade to docker 1.7.1 do the following:

  1. Install the dependencies:  
    ```  
    sudo apt-get install -y git-core curl make  
    ```  
  2. Download the latest original sources:  
    ```  
    git clone -b 'v1.7.1' --single-branch https://github.com/docker/docker.git  
    cd docker  
    ```  
  3. Create a shell script inside the directory, making it executable (we need this script because during the installation process we can get several errors like the following: _finalize namespace drop capabilities operation not permitted_.
  ```
    touch install_script.sh
  ```  
  copy the following code:
  ```  
    #!/bin/bash  
  
    curl -L https://github.com/umiddelb/armhf/raw/master/Dockerfile.armv7 > Dockerfile  
      
    RESULT=1  
    ITERATION=1  
    echo $RESULT  
  
    until [ $RESULT -eq 0 ]  
        do  
        echo "Iteration: $ITERATION"  
        if make build ; then  
            echo "Success !!";  
	    RESULT=0;  
        else  
            echo "FAIL !!";  
	    RESULT=1;  
        fi  
        ((ITERATION++))  
    
        done  
  
  
    echo "Making binaries..."  
    make binary  

    echo "Stopping docker.io..."  
    service docker.io stop  

    echo "Copying binaries to /usr/bin"  
    sudo cp bundles/1.7.1/binary/docker-1.7.1 /usr/bin  
    
    echo "Replacing old docker binaries.."  
    (cd /usr/bin; sudo mv docker _docker; sudo ln -sf docker-1.7.1 docker)  

    echo "Starting Docker service..."  
    sudo service docker.io start  

    echo "Done."  
  ```  
  make it exexutable and run
  ```  
    chmod +x install_script.sh  
    ./install_script.sh  
  ```
