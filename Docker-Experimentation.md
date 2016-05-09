### Random Notes on Docker Prototyping
This will change as I figure out the correct way to do it.

* Using docker-compose to create multiple cooperating containers. The containers are:
  * app: The rails app code and web server
  * mysql: The mysql database.
* Running Rails with the passenger.
* Modifications to config/database.yml to access the mysql server running in the other container:
  * Replaced socket with host and port.
* Addition to config/application.rb, so that rails would stop complaining about writing to the console:
    * _config.web_console.whitelisted_ips = '192.168.0.0/16'_

Dockerfile for creating the Rails app server:
 * Based on the Docker ruby:2.2 image.
 * apt-get build-essential nodejs mysql-client. Mysql-client is added so that mysql commands can
   be issued to give the chords user permissions to use the databases.

docker-compose.yml:

    app:
      build: .
      command: bundle exec rails server -p 3000 -b '0.0.0.0'
      volumes:
        - .:/app
      ports:
        - "3000:3000"
      links:
        - mysql

    mysql:
      image: mysql
      environment:
        - MYSQL_ALLOW_EMPTY_PASSWORD=1
      ports:
        - "3306"

Creating the images:

    # Build the containers
    docker-compose build                    
    # Start the rails server (app) and database (mysql) containers
    docker-compose up -d 
    # Run new app containers, each one executing one rake command.
    # The containers will stop themselves after each command.              
    docker-compose run app rake db:create
    docker-compose run app rake db:migrate
    docker-compose run app rake db:seed

* At this point a complete portal system is running and available.
* If the startup of the database complains that it is already running, that's because a mysql pid file exists in the tmp directory (in the directory you are running the docker image from). _rm -f tmp_ and run _docker-compose up -d_ again.