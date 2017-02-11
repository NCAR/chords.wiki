A CHORDS portal can now be installed and run on OSX, Windows and Linux, using Docker. The process is 
amazingly simple.

### Running a CHORDS Portal  
#### Make sure that your docker engine is installed and running.
 * OSX: [Docker for Mac](https://docs.docker.com/engine/installation/mac/#/docker-for-mac) is fantastic on the Mac.
 * W10 Pro: [Docker for Windows](https://docs.docker.com/engine/installation/windows/#/docker-for-mac)
 * W7: For us hapless Windows 7 users, we have to use the less elegant [Docker Toolbox](https://docs.docker.com/engine/installation/windows/#/docker-toolbox). 
 * Linux: See [instructions](https://docs.docker.com/engine/installation/linux/) for various flavors of this OS.
 * Raspberry Pi: See the easy to follow [[instructions|Docker-on-Raspberry-Pi]] for bringing up a Docker enabled
   Raspberry Pi.

#### Install the Docker recipe
* Open a terminal window (or _Docker Quickstart Terminal_ on W7)
* Change to a convenient directory where the configuration file will live.  
````
cd <directory of choice>
````

* Use _curl_ to fetch the configuration (_wget_ may be used also).   
````
#### On Intel systems:
curl -kL https://github.com/NCAR/chords_portal/raw/development/docker-compose.yml > docker-compose.yml
#### On Raspberry pi systems:
curl -kL https://github.com/NCAR/chords_portal/raw/development/rpi-docker-compose.yml > docker-compose.yml
````

#### Create a configuration file
 * Fetch a configuration template, and save in a file named ````.env````

````
curl -kL https://github.com/NCAR/chords_portal/raw/development/chords > .env
````
 * Edit ````.env````, and change the password fields to secure values of your choice.

#### Download the CHORDS images
* You will see many Docker layers being downloaded and extracted.  
````
docker-compose pull  
````

#### Run the CHORDS containers
````
CHORDS_DB_PW=chords_ec_demo docker-compose -p chords up -d
````

#### Monitor the CHORDS application startup (optional)
* You can watch the startup log for the chords application. It's not critical,
  but can be useful for diagnosing problems, and for monitoring the tedious
  asset compilation process, which takes several minutes on the Raspberry Pi:  
````
docker logs -f chords_app
````

#### Verify that the server is functional
* Point your browser at the CHORDS portal by entering the IP address of the system into the address bar.
It can take quite awhile for the initial page load to succeed, as the server initializes its caches. A
Raspberry Pi can take up to a couple of minutes.
(_TO DO: This section needs to be modified to explain access from external machines._)
 - On OSX, use `localhost`
 - On Linux, use ?
 - On W10, use ?
 - On W7 machines, get the IP from  the output of:  
````docker-machine ip````

* Sign in with admin@chordsrt.com (realtimedata). Immediately change the account password (under Users).

#### Shutting down the portal
````
docker-compose  -p chords down  
````
* The CHORDS database will persist and be used the next time you run the CHORDS containers.

#### Updating your portal
* Update the Docker recipe:
````
### On Intel systems:
curl -kL https://github.com/NCAR/chords_portal/raw/docker/docker-compose.yml > docker-compose.yml
### On Raspberry Pi systems:
curl -kL https://github.com/NCAR/chords_portal/raw/docker/rpi-docker-compose.yml > docker-compose.yml
````
* Update the images and resart:
````
docker-compose pull
docker-compose -p chords down
CHORDS_DB_PW=chords_ec_demo docker-compose -p chords up -d
````

### Tips
* The CHORDS server has several security keys, including `SECRET_KEY_BASE` and `CHORDS_DB_PW`. These can be specified via environment variables, on the docker-compose command. `CHORDS_DB_PW` must be provided, as shown in the preceding 
instructions. `SECRET_KEY_BASE` will default to standard value, but it is highly recommended that you change this to a
random sting of your choosing. Be sure to remember both values, as they will be needed for system restarts. We plan
to devise a more straightforward method for managing security keys.

* The Docker app has a menu entry for installing/running Kitematic(beta), which is a great tool for monitoring and controlling your docker images and containers.

* If you sleep the machine that is running docker, the docker engine time can be wrong when the machine resumes, and so the container times will be wrong. The observable symptom is that the dashboard will not display correctly, since the data queries  are made relative to the current system time. The only fix is to restart the docker engine. The clock sync problem is mentioned on the forums, with the claim that they are working on the issue.

* _Note:_: If you find that localhost is not responding, try bringing CHORDS down and back up.

### More Information  
* More [[CHORDS Docker tips|Docker-Details-and-Tips]] are available on the project wiki.
* The CHORDS docker image is served from a Docker Hub [repository](https://hub.docker.com/r/ncareol/chords_app/).