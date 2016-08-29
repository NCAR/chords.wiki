A CHORDS portal can now be installed and run on OSX, Windows and Linux, using Docker. The process is 
laughably simple.

This assumes that you have docker installed and running on your system. I found that [Docker Toolbox](https://www.docker.com/products/docker-toolbox) made this really trivial on OSX. On Windows
it was a little confusing to install Docker Toolbox, but I finally got it going by manually adding the location
of the toolbox programs to my PATH. The Linux installation of Docker was even a little more complicated, but 
detailed instructions are available.

### Quickstart

To create a portal using the CHORDS image on Docker Hub:
 * Save [this text](https://github.com/NCAR/chords_portal/raw/docker/docker-compose.yml) in _docker-compose.yml_.
 * Then:  

````
eval $(docker-machine env)  
docker-compose up -d  
````

To build and run a new CHORDS image:  

````
git clone -b docker https://github.com/NCAR/chords_portal.git  
cd chords_portal  
eval $(docker-machine env)  
docker-compose -f docker-compose-build.yml build 
docker-compose -f docker-compose-build.yml up -d  
````

Now browse to the [CHORDS portal](http://192.168.100.99) (Will take about 20 seconds for the first load.)

### Details
We discuss here the process for creating the docker image of the chords portal (named app).

Clone the docker branch of _chords_portal_. There will be three small docker related files in the top directory: 
_Dockerfile_, _docker-compose.yml_, and _docker-compose-build.yml_. _docker-compose.yml_ is for a user to run 
the CHORDS image from Docker Hub. _docker-compose-build.yml_ is for developers to build new versions of the
CHORDS image.

We are:
* Using docker-compose to create multiple cooperating containers. The containers are:
  * app: The rails app code and web server. Customized from a ruby image.
  * mysql: The mysql database. This uses a stock mysql image.
* Running Rails with _Passenger_ as the server.
* Modifications to _config/database.yml_ to access the mysql server running in the other container are:
  * Replaced socket with host and port.
* Addition to config/application.rb, so that rails would stop complaining about writing to the console:
    * _config.web_console.whitelisted_ips = '192.168.0.0/16'_

The _Dockerfile_ for creating the Rails app server is:
 * Based on the Docker ruby:2.2 image.
 * Issues "apt-get build-essential nodejs mysql-client". Mysql-client is added so that mysql commands can
   be issued to give the chords user permissions to use the databases.

Although there is a CMD in the Dockerfile which runs the server, it is overridden by the command
specified in _docker_compose.yml_, which tells _/chords_startup.sh_ to be run on initial boot up
of the Rails server.

Procedure:
 * Change to the _chords_portal_ directory.
 * Build the images:
````
docker-compose -f docker-compose-build.yml build
````
 * Create and run the containers:
````
docker-compose -f docker-compose-build.yml up -d
````   
   This will create the _mysql_ and _app_ containers. It runs _/chords_startup.sh_ in the _app_ container after it has 
   booted. This script performs various initialization tasks, and then runs the Rails server.
 
 * At this point a complete portal system is running and available. The two containers will be named _chordsportal_app_1_
   and _chordsportal_mysql_1_.

 * If you need to edit either the docker configurations or the rails code, just make your edits, kill the 
   containers, and run the docker-compose commands again.

 * If you want to edit and test the Rails code without re-builing/restarting the container,
   you can add a volume specification pointing to _/app_, in _docker-compose.yml_ This 
   lets you mirror your git working copy of _app_ to the container.

 * Use _docker tag_ and _docker push_ to tag a new build and push it to the repository. Without explicit versioning, it will be versioned as _:latest_:

````
docker tag chordsportal_app mistermartin/chordsportal_app
docker push
````

### Hints
 * I've found _kitematic_ (installed as part of the Docker Toolbox on OSX) to be very convenient for
   managing the containers. Use it to kill the container by hitting the X button. If a container is 
   running a web server, _kitematic_ even provides a button that you can mash to open a page in your browser,
   pointed at the server. It also shows the console output from the containers.
 * It's incredibly useful to be able to run _bash_ in the containers and poke around, for debugging or whatever:

````
Lucy:chords_portal martinc$ docker exec -it chordsportal_app_1 /bin/bash  
root@d09f2f8cc8c8:/app# uname -a                                                        
root@d09f2f8cc8c8:/app# uname -sno  
Linux d09f2f8cc8c8 GNU/Linux  
Lucy:chords_portal martinc$  
````

* Connect to the dockerized database _from the docker host_, using the port number provided by docker:  

````
docker ps -a  
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                     NAMES  
404b87e9c70d        chordsportal_app    "bundle exec bash -c "   About an hour ago   Up 5 minutes        0.0.0.0:80->80/tcp        chordsportal_app_1  
0ee3323c34a4        mysql               "docker-entrypoint.sh"   About an hour ago   Up About an hour    0.0.0.0:32769->3306/tcp   chordsportal_mysql_1  

mysql -u root -P 32769 -h 0.0.0.0 chords_demo_development
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 16
Server version: 5.7.12 MySQL Community Server (GPL)

Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
````


