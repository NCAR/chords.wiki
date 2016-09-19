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

