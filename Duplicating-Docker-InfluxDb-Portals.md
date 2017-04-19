These are the steps to duplicate a CHORDS portal that is running Influxdb. There are three main steps:
1. Duplicate the portal configuration, using the CHORDS configuration export/import function.
2. Duplicate the Influxdb database, using the so-called 'line' protocol. The line protocol is used because we 
want to copy only the data in the database, rather than the complete database configuration with all of 
its metadata, shards, etc.
3. Duplicate the Grafana dashboards.

## CHORDS Portal Configuration Migration

## Influxdb Database Migration

* Run the ```influx_inspect``` command on the influxdb container, to create the database dump:
```
> docker exec -it chords_influxdb influx_inspect export -database chords_ts_production  \
  -datadir /var/lib/influxdb/data -waldir /var/lib/influxdb/wal -compress -out chords-influxdb.line
writing out tsm file data for chords_ts_production/autogen...complete.
writing out wal file data for chords_ts_production/autogen...complete.
> docker cp chords_influxdb:chords-influxdb.line
> ls -lh chords-influxdb.line 
-rw-r--r-- 1 root root 2.9M Apr 19 15:26 chords-influxdb.line
> docker exec -it chords_influxdb rm chords-influxdb.line  # remove the dump file from the container
```

* Copy _chords-influxdb.line_ to the new portal host.

* Run the ```influxdb``` command on the new portal, to populate influxdb:
```
```

## Grafana Dashboard Migrations
