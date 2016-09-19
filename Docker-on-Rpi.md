### Hypriot
[[Hypriot|hypriot.com]]

### Flashing the Boot Card
A complete Docker ready Rpi is available from Hypriot. Follow these 
[[Instructions|http://blog.hypriot.com/post/releasing-HypriotOS-1-0/]]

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

