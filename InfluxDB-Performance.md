### Performance
Times are determined from the total time reported in the Rails log:
````
 tail -f log/production.log | grep Completed
I, [2016-11-25T23:29:44.694482 #48]  INFO -- : Completed 200 OK in 4573ms (Views: 11.7ms | ActiveRecord: 4535.9ms)
````

|System | Branch | N Vars | N Timetags |Database Samples|        Time(s)         |
|----|--------|--------|--------|------------|----------|------------------------------------|
|**11/24/2016 Create and serve one day CSV file**|
|AWS t2.small|influx|5|   23967   | 1.06M               |3.172|
|AWS t2.small|docker|5|   23757   | 1.15M               |9.192|
|OSX         |influx|5|   23323   | 5.50M               |2.501|
|**11/25/2016 Dashboard Refresh**|
|AWS t2.small|influx|5|     | 1.49M                     |1.225|
|AWS t2.small|docker|5|     | 1.57M                     |4.573|
|OSX         |influx|5|     | 5.93M                     |4.624|
|**11/28/2016 Dashboard Refresh**|
|AWS t2.small|influx|5|     | 2.77M                     |5.499|
|AWS t2.small|docker|5|     | 2.87M                     |8.692|
|OSX         |influx|5|     | 7.15M                     |5.735|
|**11/28/2016 Create and serve one day CSV file**|
|AWS t2.small|influx|5|     | 2.77M               |3.211|
|AWS t2.small|docker|5|     | 2.87M               |failed|
|OSX         |influx|5|     | 7.15M               |2.516|
|**11/28/2016 InfluxDB V1.1**|
|**11/28/2016 Dashboard Refresh**|
|AWS t2.small|influx|5|     | 2.77M                     |4.971|
|AWS t2.small|docker|5|     | 2.87M                     |8.597|
|OSX         |influx|5|     | 7.15M                     |4.676|
|**11/28/2016 Create and serve one day CSV file**|
|AWS t2.small|influx|5|     | 2.77M               |3.065|
|AWS t2.small|docker|5|     | 2.87M               |failed, > 25|
|OSX         |influx|5|     | 7.15M               |1.968|


