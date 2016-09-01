````
docker-compose up -d
````

````
$ docker ps -a                                                                             
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                     NAMES
CONTAINER ID        IMAGE                     COMMAND                  CREATED              STATUS              PORTS                     NAMES
cb2a99919773        mistermartin/chords_app   "bundle exec bash -c "   About a minute ago   Up About a minute   0.0.0.0:80->80/tcp        chords_app
64fb76fd1529        mysql                     "docker-entrypoint.sh"   About a minute ago   Up About a minute   0.0.0.0:32770->3306/tcp   chords_mysql
````

````
docker run --rm --volume chordsportal_chords-mysql:/var/lib/mysql alpine du -sh /var/lib/mysql/
````

````
docker-compose down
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
