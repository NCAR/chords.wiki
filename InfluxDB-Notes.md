[InfluxDB](https://docs.influxdata.com/influxdb/v1.0/) is a DBMS optimized for time series applications. It is part of a suite of tools from [influxdata](https://docs.influxdata.com/). In their words, it is "...built from the ground up to handle high write and query loads."

Baron Schwartz has a good [blog entry](http://www.xaprb.com/blog/2014/03/02/time-series-databases-influxdb/) which
discusses time-series database offerings, with a focus on InfluxDB.

### Concepts
Carefully read the [influxdb key concepts](https://docs.influxdata.com/influxdb/v1.0/concepts/key_concepts/). It's 
very helpful.

* Performance is achieved by implementing influxdb on a non-relational database. However, 
  it has a [query language](https://docs.influxdata.com/influxdb/v1.0/query_language/) that is very
  much in the flavor of SQL. They also provide a [command interface](https://docs.influxdata.com/influxdb/v1.0/tools/shell/)
  that is useful for experimentation and administration.
* Many of the administrative features of standard RDMS are included, such as user accounts, multiple databases, etc. 
  If you find you need a certain administrative capability, it is probably there.
* By design, the system is *not* efficient for arbitrary data updates and deletes. This is in keeping with its target
  as a time series application. 
* [Retention policy](https://docs.influxdata.com/influxdb/v1.0/concepts/key_concepts/#retention-policy) is a 
  key capability. Data older than the retention period will be automatically aged off. This is in keeping with 
  the CHORDS philosophy, and should be very handy.
* Data points are saved in a structure called a _measurement_, which feels very similar to an SQL table. (Comment: the
  similarity is stated by influxdb. Measurement does not seem to be a very appropriate name; it implies an
  individual observation rather than a table, But that's the way it is).
* The measurement table contains the points, which are keyed by _time_, _tags_ and _fields_. Time and tags are
  indexed, making it very efficient in search queries. Fields are not indexed. The collection of measurements, 
  tags and fields could be considered the schema for your database.
* A combination of the tag values is known as a _series_, and the number of unique series is the cardinality of the
  measurement. (Again, series seems like an odd identifier for this concept.)
* The cardinality determines the database performances, and thus it pays to tailor this appropriately for the
  application. According to the 
  [docs](https://docs.influxdata.com/influxdb/v1.0/guides/hardware_sizing/#general-hardware-guidelines-for-a-single-node),
  cardinalities of less than 100k are quite manageable on low end servers. For instance, this would support a schema 
  of three tags, each with 464 distinct values (464^3 == 100k).

### A Schema for CHORDS

Retain and use the ActiveRecord schema for all models except Measurement.

Create an influxdb schema as:

| Tag           | Field |   # of Unique    | CHORDS Active Record |                             |
|---------------|-------|------------------|----------------------|-----------------------------|
| site          |       |          10      | Site.id              |                             |
| instrument    |       |          20      | Instrument.id        |                             |
| var           |       |         200      | Var.id               | 10 variables per instrument |
| test          |       |           2      | Measurement.test     |                             |
|               | value |          N/A     | Measurement.value    |                             |

This schema, with a generous number of unique values, results in a cardinality of 10x20x200 = 40,000. 

The cardinality could be reduce by a factor of the number of instruments, if the variable id was repeated 
between instruments. Should we add an "inst_var_id" id to the rails schema? It would be an integer
which runs from 1 to the number of variables for a given instrument. Then the number of unique var tags would be 
equal to the maximum number of variables for all instruments.

In the current Active Record implementation, the variable id is unique across all instruments and sites. This might 
be taken advantage of in order to reduce the cardinality.

Influxdata provides guidance for [hardware sizing](https://docs.influxdata.com/influxdb/v1.1/guides/hardware_sizing/).
Note that their minimum recommendation calls for at least 2 GB ram / 2 cpu cores. AWS t2.micro only provides 
1GB/1core, and AWS t2.small provides 2GB/1core.

### influxdb-ruby

[influxdata/influxdb-ruby](https://github.com/influxdata/influxdb-ruby) provides a ruby binding for InfluxDB.
The *InfluxDB::Client* is the way that you access the database. A significant number of hashed values
are provided to the constructor in order to establish the database configuration. These are described
mostly in the *InfluxDB::Config* class.

### influxer
[palkan/influxer](https://github.com/palkan/influxer) provides an ActiveRecord style interface to InfluxDB. It is
built on influxdb-ruby. A gem is provided.

Queries return an *Influxer::Relation* object, which seems to be similar to ActiveRecord query results. It holds
a collection of points. Convert it to an array (.to_a) in order to iterate through the points.

### Administration
The database server provides a web interface that is great for database maintenance and query testing. It 
is available on port 8083. The CHORDS docker-compose exports this port from the chords_influxdb container.
However, it is not currently it is not exported by the AWS CloudFormation template (*bin/cloudformation/docker.template*).

We are not currently making use of the authentication mechanisms that are supported. This will need to be
implemented.

### Performance
Times are determined from the total time reported in the Rails log:
````
 tail -f log/production.log | grep Completed
I, [2016-11-25T23:29:44.694482 #48]  INFO -- : Completed 200 OK in 4573ms (Views: 11.7ms | ActiveRecord: 4535.9ms)
````

|System | Branch | N Vars | N Timetags |Database Samples|        Time(s)         |
|----|--------|--------|--------|------------|----------|------------------------------------|
|**11/24/2016 Create and seerve one day CSV file**|
|AWS t2.small|influx|5|   23967   | 1.06M               |3.172|
|AWS t2.small|docker|5|   23757   | 1.15M               |9.192|
|OSX         |influx|5|   23323   | 5.50M               |2.501|
|**11/25/2016 Dashboard Refresh**|
|AWS t2.small|influx|5|     | 1.49M                     |1.225|
|AWS t2.small|docker|5|     | 1.57M                     |4.573|
|OSX         |influx|5|     | 5.93M                     |4.624|



### Development Status
Reported in an email 22 Nov 2016:

````
I've got the CHORDS influxdb prototype to the point where we can do some side by side 
performance testing. Most CHORDS features are available, but the following are 
notably absent:

- table relationships, I.e if you change an instrument, variable or site identifier, 
  these changes are not propagated to the time series database.
- "data trimming" is not implemented.
- the dashboard storage summary is not implemented.
- the json download format needs to be updated.

We now have docker hub images tagged as :mysql and :influxdb, reflecting the 
docker and influxdb branches in github.

I updated the cloud formation template so that you can select either branch when 
bringing up an AWS CHORDS system. 

I have two t2.micro instances running on Amazon:
MySQL image: http://<redacted>.compute.amazonaws.com
InfluxDB image: http://<redacted>.us-west-2.compute.amazonaws.com

I'm running the simulator to add measurements to the databases. We can compare 
performance and usability as the databases grow. My impression during development 
is that the dashboard generation and data download creation are significantly faster, 
but we need a true dual test to validate this.
````
