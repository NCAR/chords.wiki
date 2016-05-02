### Random Notes on Docker Prototyping
This will change as I figure out the correct way to do it.

* Using docker-compose to create multiple cooperating containers. The containers are:
  * app: The rails app code and web server
  * mysql: The mysql database.
* Running Rails with the builtin WEBrick server. A next step is to add nginx.
* Modifications to config/database to access the mysql server running in the other container:
  * Removed username, password and socket.
  * Added host, port.
  * Need to figure out how to do the username/password specification, especially for production mode.
* Addition to config/application.rb, so that rails would stop complaining about writing to the console:
    * _config.web_console.whitelisted_ips = '192.168.0.0/16'_

Dockerfile for CHORDS rails server:

    FROM ruby:2.2 
    MAINTAINER martinc@ucar.edu
    
    # Install apt based dependencies required to run Rails as 
    # well as RubyGems. As the Ruby image itself is based on a 
    # Debian image, we use apt-get to install those.
    RUN apt-get update && apt-get install -y \ 
      build-essential \ 
      nodejs
    
    # Configure the main working directory. This is the base 
    # directory used in any further RUN, COPY, and ENTRYPOINT 
    # commands.
    RUN mkdir -p /app 
    WORKDIR /app
    
    # Copy the Gemfile as well as the Gemfile.lock and install 
    # the RubyGems. This is a separate step so the dependencies 
    # will be cached unless changes to one of those two files 
    # are made.
    COPY Gemfile Gemfile.lock ./ 
    RUN gem install bundler && bundle install --jobs 20 --retry 5
      
    # Copy the main application.
    COPY . ./
    
    # Expose port 3000 to the Docker host, so we can access it 
    # from the outside.
    EXPOSE 3000
    
    # Configure an entry point, so we don't need to specify 
    # "bundle exec" for each of our commands.
    ENTRYPOINT ["bundle", "exec"]
    
    # The main command to run when the container starts. Also 
    # tell the Rails dev server to bind to all interfaces by 
    # default.
    CMD ["rails", "server", "-b", "0.0.0.0"]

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