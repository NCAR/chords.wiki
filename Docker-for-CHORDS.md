A CHORDS portal can now be installed and run on OSX, Windows and Linux, using Docker. The process is 
amazingly simple.

### Running a CHORDS Portal  
* Make sure that your docker engine is installed and running. 
 * OSX: [Docker for Mac](https://docs.docker.com/engine/installation/mac/#/docker-for-mac) is fantastic on the Mac.
 * W10: Untested yet, but [Docker for Windows](https://docs.docker.com/engine/installation/windows/#/docker-for-mac) should be just as great on Windows 10 Pro. 
 * W7: For us hapless Windows 7 users, we have to use the less elegant [Docker Toolbox](https://docs.docker.com/engine/installation/windows/#/docker-toolbox). 
 * Linux: See [instructions](https://docs.docker.com/engine/installation/linux/) for various flavors of this OS.

* Open a terminal window (or _Docker Quickstart Terminal_ on W7), and change 
to a convenient directory where the configuration file will live.  
````
cd <directory for the configuration file>
````

* Use _curl_ to fetch the configuration (_wget_ may be used also).   
````
### On Intel systems:
curl -L https://github.com/NCAR/chords_portal/raw/docker/docker-compose.yml > docker-compose.yml
### On Raspberry pi systems:
curl -L https://github.com/NCAR/chords_portal/raw/docker/rpi-docker-compose.yml > docker-compose.yml
````

* Download the CHORDS images.  
````
docker-compose  pull  
````

* Run the CHORDS containers.
````
docker-compose -p chords up -d
````

* Browse to the portal on your [localhost](http://localhost). It may take a couple minutes and several page reloads before the CHORDS server is initially available. (On W7 systems, you may need to run `docker-machine ip`, and use the displayed address as the URL).

* Sign in with admin@chordsrt.com (realtimedata). Immediately change the account password (under Users).

* Shutting down the portal.
````
docker-compose  -p chords down  
````

The CHORDS database will persist and be used the next time you run the CHORDS containers.

The Docker app has a menu entry for installing/running Kitematic(beta), which is a great tool for monitoring and controlling your docker images and containers.

_Note:_: If you find that localhost is not responding, try bringing CHORDS down and back up.

### More Information  
* More [CHORDS Docker tips](Docker-Details-and-Tips) are available on the project wiki.
* The CHORDS docker image is served from a Docker Hub [repository](https://hub.docker.com/r/ncareol/chords_app/).