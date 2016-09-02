### Intro
- The _alpine_ image provides a very lightweight image suitable for many basic Linus tasks.
- The original Docker technique used a _Data Only Container_. Docker v1.6 introduced
  _Named Data Volumes_, which apparently are now the preferred technique. They let you 
  create a named persistent volume, that can be easily manipulated. Typically you just
  run an _alpine_ container, to execute commands to access what ever is in the volume.
  This is demonstrated below.
- _docker-composer_ has a new format, identified by `version: '2'`, which breaks the 
  configuration into three sections: services, volumes, and networks. Named volumes are designated
  in the volumes section.

### Procedures
#### Start the CHORDS containers. 

Assign a project name of _chords_. Otherwise the
directory name that we are running from is assigned as the project name, and which case all
containers and volumes would be prefixed by that directory name.
````
$ docker-compose --project-name chords up -d
Creating network "chords_default" with the default driver
Creating volume "chords_mysql-data" with default driver
Creating chords_mysql
Creating chords_app
````

#### List the containers
````
$ docker ps -a
CONTAINER ID        IMAGE                     COMMAND                  CREATED             STATUS              PORTS                     NAMES
049dc05c5a06        mistermartin/chords_app   "bundle exec bash -c "   57 seconds ago      Up 51 seconds       0.0.0.0:80->80/tcp        chords_app
ed97fcc98926        mysql                     "docker-entrypoint.sh"   57 seconds ago      Up 56 seconds       0.0.0.0:32772->3306/tcp   chords_mysql
````

#### List the named volumes 

It's not clear what all of the anonymous volumes are about.
````
$ docker volume ls
DRIVER              VOLUME NAME
local               037c190667ed622b5aa519613a13fa6bbb9877b6001e645e85b50ce0af292b4e
.
.
.
local               c9446cc3ed8a5c19f54c4b93e66bef52d0cc37143c799d57d6b8020a4655d824
local               chords_mysql-data
local               d04a1634c7106761468fc26f2b26456686f099db1748d00c3e53dc13c4068b43
.
.
.
local               ffd5e7f36d312b661645ee175ecb6825a927d1b91c6f9661b8b7297a1cccee57
````

#### Examine the size of the CHORDS mysql database

Use the _alpine_ base image to execute the
_du_ command. Note that the _--rm_ switch on the docker _run_ command
means that the container will be removed after it has run.
````
$ docker run --rm --volume chords_mysql-data:/var/lib/mysql alpine du -sh /var/lib/mysql/

199.0M	/var/lib/mysql/
````

#### List the _chords_mysql-data_ volume
````
$ docker run --rm --volume chords_mysql-data:/var/lib/mysql alpine ls -an /var/lib/mysql/ 
total 176176
drwxr-xr-x    7 999      999           4096 Sep  1 05:55 .
drwxr-xr-x    6 0        0             4096 Sep  1 05:57 ..
-rw-r--r--    1 0        0                0 Sep  1 05:54 CHORDS_SEEDED
-rw-r-----    1 999      999             56 Sep  1 05:53 auto.cnf
drwxr-x---    2 999      999           4096 Sep  1 05:54 chords_demo_development
drwxr-x---    2 999      999           4096 Sep  1 05:54 chords_demo_test
-rw-r-----    1 999      999            938 Sep  1 05:55 ib_buffer_pool
-rw-r-----    1 999      999       50331648 Sep  1 05:55 ib_logfile0
-rw-r-----    1 999      999       50331648 Sep  1 05:53 ib_logfile1
-rw-r-----    1 999      999       79691776 Sep  1 05:55 ibdata1
drwxr-x---    2 999      999           4096 Sep  1 05:53 mysql
drwxr-x---    2 999      999           4096 Sep  1 05:53 performance_schema
drwxr-x---    2 999      999          12288 Sep  1 05:54 sys
````

#### Dump the CHORDS database to a backup file on the host system
````
$ docker exec chords_mysql sh -c 'exec mysqldump --all-databases' > chords-database-backup.sql

````

#### Bring the CHORDS containers down. 

````
$ docker-compose --project-name chords down 
Stopping chords_app ... done
Stopping chords_mysql ... done
Removing chords_app ... done
Removing chords_mysql ... done
Removing network chords_default
````
Note that the database named volume (_chords_mysql-data_) is still available.

#### Destroy the CHORDS database named volume
````
docker volume rm chords_mysql-data
````

#### Deploying a new version of CHORDS
Make sure that your local changes have been committed and pushed to github. Now create the
image and push it to docker hub:
````
cd <working directory>
docker-compose build
docker push mistermartin/chords_app
````  

On the systems running the CHORDS server, update your CHORDS _docker-compose.yml_. Then:
````
cd <directory containing docker-compose.yml>
docker-compose -p chords down
docker-compose pull
docker-compose -p chords up -d
````  
The existing database will be retained.

**Important**: This currently only works if a database migration is not needed! The chords_start.sh script needs to be updated to do database migrations.



