A CHORDS portal can now be installed and run on OSX, Windows and Linux, using Docker. The process is 
laughably simple.

## CHORDS: Cloud Hosted Real-time Data Services for the Geosciences  

### Running a CHORDS Portal  
1. Make sure that your docker is installed and running. [Docker for Mac](https://docs.docker.com/engine/installation/mac/#/docker-for-mac) is fantastic on OSX, as is [Docker for Windows](https://docs.docker.com/engine/installation/windows/#/docker-for-mac) on Windows 10 Pro.  
2. Copy this [text](https://github.com/NCAR/chords_portal/raw/docker/docker-compose.yml) into a file named docker-compose.yml (this file can live anywhere you want it to).  
3. Download the CHORDS images:   
Open a terminal window (_Docker Quickstart Terminal_ on W7).
````
cd <directory containing docker-compose.yml>  
docker-compose  pull  
````
4. Run the CHORDS containers:
````
docker-compose  -p chords up -d
````
5. Browse to the portal on your [localhost](http://localhost). It may take a couple minutes and several page reloads before the CHORDS server is initially available. (On W7 systems, you may need to run `docker-machine ip`, and use the displayed address as the URL).
6. Login with admin@chordsrt.com (realtimedata). Immediately change the account password (under Users).
7. To shut down the portal:
Open a terminal window.
````
docker-compose  -p chords down  
````

The CHORDS database will persist and be used the next time you run the CHORDS containers.

The Docker app has a menu entry for installing/running Kitematic(beta), which is a great tool for monitoring and controlling your docker images and containers.

### More Information  
* Find information on CHORDS at the [user site](http://chordsrt.com).  
* The [project](https://github.com/NCAR/chords_portal) is hosted at GitHub.  
* More [CHORDS Docker tips](Docker-Details-and-Tips) are available on the project wiki.