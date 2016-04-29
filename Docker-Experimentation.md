## Random Notes on Docker Prototyping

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

    docker-compose build
    docker-compose up -d  
    docker-compose run app rake db:create
    docker-compose run app rake db:migrate
    docker-compose run app rake db:seed

* If the startup of the database complains that it is already running, that's because a mysql pid file exists in the tmp directory (in the directory you are running the docker image from). _rm -f tmp_ and run _docker-compose up -d_ again.