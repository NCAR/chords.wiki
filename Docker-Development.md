````
docker-compose up -d
````

````
$ docker ps -a                                                                             
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                     NAMES
bab915fb248f        chordsportal_app    "bundle exec bash -c "   About an hour ago   Up About an hour    0.0.0.0:80->80/tcp        chordsportal_app_1
9e924af8d3c0        mysql               "docker-entrypoint.sh"   About an hour ago   Up About an hour    0.0.0.0:32779->3306/tcp   chordsportal_mysql_1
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
docker exec chordsportal_mysql_1 sh -c 'exec mysqldump --all-databases' > chords-databases.sql
````
