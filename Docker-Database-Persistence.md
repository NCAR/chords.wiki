### Persistent File Stores
- The original Docker technique used a _Data Only Container_. But introduced in Docker v1.6
  was the _Named Data Volumes_, which apparently are now the preferred technique.
- _docker-composer_ has a new format, identified by `version: '2'`, which breaks the 
  configuration into three sections: services, volumes, and networks. Named volumes are designated
  in the volumes section.
