### Hypriot
[[Hypriot|hypriot.com]]

### To Do
- apt-get _phusion passenger_ and _nginx_. I think there are rpi packages.

### Flashing the Boot Card
A complete Docker ready Rpi is available from Hypriot. Follow these 
[[Instructions|http://blog.hypriot.com/post/releasing-HypriotOS-1-0/]]

### Tips
- If you get a complaint about the certificate when pulling docker images, it's probably because the 
  system time is wrong. `date -s 20190919T18:43:21`

### Add Swap Space
When Phusion Passenger is started in the chords_app container, it tries
to install itself, but finds that a pre-compiled binary is not available.
So it tries to compile itself. However, it will fail it there is not enough 
swap space. So create some:
````
  sudo dd if=/dev/zero of=/swap bs=1M count=1024
  sudo mkswap /swap
  sudo swapon /swap
````

### Run/stop the CHORDS Docker images
````
curl -L https://raw.githubusercontent.com/NCAR/chords_portal/docker/docker-compose-rpi.yml > docker-compose-rpi.yml
docker-compose -f docker-compose-rpi.yml pull
docker-compose -f docker-compose-rpi.yml -p chords up -d
docker-compose -f docker-compose-rpi.yml -p chords down

````
If you watch the chords_app log, you will see that it is spending a long time
building Phusion Passenger:
````
docker logs -f chords_app
dos2unix: converting file ./chords_start.sh to Unix format ...
CHORDS environment settings:
CHORDS_GIT_SHA=b67ea28ea633cab3a3ca9b9aa640510cf59a7b54
CHORDS_GIT_BRANCH=docker
CHORDS_BUILD_TIME=2016-09-19 04:50:55 UTC
BUNDLER_ORIG_PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=b6fd27655eb4
GEM_HOME=/usr/local/bundle
CHORDS_GIT_BRANCH=docker
LC_ALL=C.UTF-8
CHORDS_GIT_SHA=b67ea28ea633cab3a3ca9b9aa640510cf59a7b54
CHORDS_BUILD_TIME=2016-09-19 04:50:55 UTC
BUNDLE_APP_CONFIG=/usr/local/bundle
PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
RUBY_DOWNLOAD_SHA256=5ffc0f317e429e6b29d4a98ac521c3ce65481bfd22a8cf845fa02a7b113d9b44
PWD=/app
RUBY_MAJOR=2.2
HOME=/root
SHLVL=2
BUNDLE_GEMFILE=/app/Gemfile
DEBIAN_FRONTEND=noninteractive
RUBYOPT=-rbundler/setup
BUNDLE_BIN_PATH=/usr/local/bundle/gems/bundler-1.13.1/exe/bundle
RUBY_VERSION=2.2.2
RUBYLIB=/usr/local/bundle/gems/bundler-1.13.1/lib
BUNDLER_VERSION=1.13.1
_=/usr/bin/env
**** /var/lib/mysql/CHORDS_SEEDED was found. Database will not be created.
Migrating rails database.
**** /var/lib/mysql/CHORDS_SEEDED was found. Database will not be seeded.
Starting passsenger.
 --> Downloading a Phusion Passenger agent binary for your platform
     Could not download https://oss-binaries.phusionpassenger.com/binaries/passenger/by_release/5.0.25/agent-armv7l-linux.tar.gz: The requested URL returned error: 404 Not Found
     Trying next mirror...
     Could not download https://s3.amazonaws.com/phusion-passenger/binaries/passenger/by_release/5.0.25/agent-armv7l-linux.tar.gz: The requested URL returned error: 403 Forbidden
     ------------------------------------------
     Sorry, no precompiled agent binary is available for your platform.

---------------------------------------

The Phusion Passenger agent binary could not be downloaded. Compiling it from source instead.

Checking for required software...

 * Checking for C compiler...
      Found: yes
      Location: /usr/bin/cc
 * Checking for C++ compiler...
      Found: yes
      Location: /usr/bin/c++
 * Checking for Rake (associated with /usr/local/bin/ruby)...
      Found: yes
      Location: /usr/local/bin/ruby /usr/local/bin/rake
 * Checking for Curl development headers with SSL support...
      Found: yes
      curl-config location: /usr/bin/curl-config
      Header location: /usr/include/curl/curl.h
      Version: libcurl 7.38.0
      Usable: yes
      Supports SSL: yes
 * Checking for OpenSSL development headers...
      Found: yes
      Location: /usr/include/openssl/ssl.h
 * Checking for Zlib development headers...
      Found: yes
      Location: /usr/include/zlib.h

Not compiling with optimizations.
Compiling Phusion Passenger agent...

````

