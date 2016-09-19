### Flashing the Boot Card
Follow these [[Instructions|http://blog.hypriot.com/post/releasing-HypriotOS-1-0/]]

### Add Swap Space

````
  sudo dd if=/dev/zero of=/swap bs=1M count=1024
  sudo mkswap /swap
  sudo swapon /swap
````

### Run the CHORDS Docker images

