### Hypriot
[[Hypriot|http://hypriot.com]]

### To Do

### Flashing the Boot Card
A complete Docker ready Raspberry Pi O/S image is available from Hypriot. Follow these 
[[Instructions|http://blog.hypriot.com/post/releasing-HypriotOS-1-0/]] to flash the Rpi microSD card. It's very simple.
* Set the hostname by specifying `-n chords` in the flash command. This will give the system an IP name of chords.local.

### Boot Up
Boot up the pi system and login:  
````
ssh pirate@chords.local # password: hypriot
````
Set the system time (UTC), which is necessary for the repository pulls to pass authentication:  
````
sudo date -s 20160920T2021
````

### Install and run CHORDS
Follow the standard [CHORDS Docker instructions](Docker-for-CHORDS).
### Tips
- If you get a complaint about the certificate when pulling docker images, it's probably because the 
  system time is wrong. `date -s 20190919T18:43:21`

