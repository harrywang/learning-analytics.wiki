In many cases, **DATETIME** format data are stored as the UTC time in the database. But for the analysis, we need to transform data from the UTC time to the local time.

This can be done using SQL in the database. 
Note1: the date of daylight saving time varies across years. The example below used the year of 2015 as an example.
Note2: the difference between the UTC time and the local time depends on the timezone of the local area. The example below used the timezone of USA/NewYork. 
```
#### summer time
update canvas_data.requests_15f_misy160_019 set timestamp=timestampadd(hour,-4,timestamp)  where
 timestamp <= str_to_date('2015-11-01 05:59:59','%Y-%m-%d %H:%i:%s');

###winter time
 update canvas_data.requests_15f_misy160_019 set timestamp=timestampadd(hour,-5,timestamp)  where
 timestamp >= str_to_date('2015-11-01 06:00:00','%Y-%m-%d %H:%i:%s');
```