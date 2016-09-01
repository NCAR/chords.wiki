````
$ docker-compose --project-name chords up -d         
Creating volume "chords_chords-mysql" with default driver
Creating chords_mysql
Creating chords_app
````

````
$ docker ps -a
CONTAINER ID        IMAGE                     COMMAND                  CREATED             STATUS              PORTS                     NAMES
049dc05c5a06        mistermartin/chords_app   "bundle exec bash -c "   57 seconds ago      Up 51 seconds       0.0.0.0:80->80/tcp        chords_app
ed97fcc98926        mysql                     "docker-entrypoint.sh"   57 seconds ago      Up 56 seconds       0.0.0.0:32772->3306/tcp   chords_mysql
````
````
$ docker volume ls
DRIVER              VOLUME NAME
local               037c190667ed622b5aa519613a13fa6bbb9877b6001e645e85b50ce0af292b4e
.
.
.
local               c9446cc3ed8a5c19f54c4b93e66bef52d0cc37143c799d57d6b8020a4655d824
local               chords_chords-mysql
local               d04a1634c7106761468fc26f2b26456686f099db1748d00c3e53dc13c4068b43
.
.
.
local               ffd5e7f36d312b661645ee175ecb6825a927d1b91c6f9661b8b7297a1cccee57
````
````
$ docker-compose --project-name chords down
Stopping chords_app ... done
Stopping chords_mysql ... done
Removing chords_app ... done
Removing chords_mysql ... done
Removing network chords_default
````

````
docker run --rm --volume chords_chords-mysql:/var/lib/mysql alpine du -sh /var/lib/mysql/
````

````
docker run --rm --volume chordsportal_chords-mysql:/var/lib/mysql alpine ls -an /var/lib/mysql/ 
````

````
docker volume rm chordsportal_mysql-data
````

````
docker exec chords_mysql_1 sh -c 'exec mysqldump --all-databases' > chords-databases.sql
````
