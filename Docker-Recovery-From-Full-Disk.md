This emergency recovery was triggered by issue #375.

The tzvolcano portal ran out of disk space. These are the relevant factors:
* The m3.large instance creates a root disk of 8G. We typically bump this up to 20G for tzvolcano.
* But the instance type of m3.large had created a root disk of type standard. Normally
  the volume page shows a disk type of 'gp2' for other instance types.
* It appears that you can't resize this type of disk.

I was able to log into tzvolcano, but I couldn't do anything with docker, due to the lack of disk space. To increase the disk space, I did the following:
* Stop the tzvolcano instance.
* Write down the availability zone of the instance (uswest-2b).
* Write down the root device name for the instance (/dev/sda1).
* Made a snapshot of the original volume.
* Created a new volume from the snapshot. The new volume was 20G, on the SSD media, with the previous availability zone.
* Detach the old volume from the instance.
* Attach the new volume to the instance, with the same disk device name.
* Restart the instance.

I ssh'ed back into tzvolcano. It now had plenty of free disk space. However, docker was completely hosed, apparently from
a corrupted devicemapper scheme. Any docker command would produce a result such as:
```
[root@ip-172-31-45-116 ~]# docker pull alpine
Using default tag: latest
latest: Pulling from library/alpine
88286f41530e: Extracting [==================================================>]  1.99 MB/1.99 MB
failed to register layer: devmapper: Thin Pool has 47639 free data blocks which is less than minimum required 163840 free data blocks. Create more free space in thin pool or use dm.min_free_space option to change behavior
```


