Instructions to install and configure the Owncloud and dLimen on a Raspberry Pi 2 (Model B) running Ubuntu 14.04 server and Docker 1.0.1

* [Dockerized Owncloud](#dockerized-owncloud-installation)
* [dLimen Installation](#install-dlimen)


## Dockerized Owncloud Installation

1. Clone the Owncloud repository
  ```
  git clone https://github.com/docker-library/owncloud.git  
  cd owncloud
  ```

2. Define starting point of the docker image
  ```
  sed -i 's/FROM php:5.6-apache/FROM armv7\/armhf-php:5.6-apache/' 8.1/Dockerfile
  ```

3. Build the image
  ```
  cd 8.1  
  docker build -t armhf-owncloud .  
  ```
  **Important:** During the building process you may get the following error between consecutive building steps. This is due to a bug found in Docker v.1.0.1. Just give the build command again and the process will resume (you may need to give the command more than 1 times)
  ```
  ERROR: `finalize namespace drop capabilities operation not permitted`
  ```

4. Create the persistent data folder for owncloud
  ```  
  mkdir -p /var/www/owncloud-data  
  chown -R www-data.www-data /var/www  
  ```

5. Initialize the container
  ```
  docker run -d --name owncloud -v /var/www/owncloud-data:/var/www/html/data -p 80:80 armhf-owncloud    
  ```  
  From now on you can start the container with:
  ```
  docker start owncloud  
  ```
  and stop the container with  
  ```
  docker stop owncloud  
  ```  

## Install dLimen
1. Clone the dLimen repository
  ```
  git clone https://github.com/ellak-monades-aristeias/dlimen.git  
  cd dlimen  
  ```

2. Install the dependencies
  ```  
  sudo apt-get install -y python-setuptools python-gobject  
  ```

3. Finish installation
  ```  
  sudo python setup.py install
  sudo python setup.py dlimen    
  ```  
