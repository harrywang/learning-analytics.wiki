Note: The following steps were tested on Windows 10 Home 64 bits, MySQL 10.1.13-MariaDB(x86_64) and MySQL Workbench 6.3.7 CE(x86_64), Python 3.5(32 bit), PyMySQL 0.7.9

### **Create a table in database**
* Choose the database planed to use:
  
  In MySQL Workbench 6.3.7, there are two ways:
  1. find the database you want to use in the left side bar item SCHEMALS and click right button. And then choose the first item: Set as Default Schema.
  2. Type `USE <DATABASENAME>` in the query
* Create a table:
  In the query, for example, we want to create a table named 'requests':
  
```
CREATE TABLE `requests` (
  `id` varchar(36) DEFAULT NULL COMMENT 'Request ID assigned by the canvas system to the request.',
  `timestamp` datetime DEFAULT NULL COMMENT 'Timestamp when the request was made in UTC.',
  `timestamp_year` varchar(256) DEFAULT NULL COMMENT 'Year when the request was made.',
  `timestamp_month` varchar(256) DEFAULT NULL COMMENT 'Month when the request was made.',
  `timestamp_day` varchar(256) DEFAULT NULL COMMENT 'Day when the request was made.',
  `user_id` bigint(20) DEFAULT NULL COMMENT 'Foreign key in user_dim for the user that made the request. If the request was made by one user masquerading as another, then this column contains the ID of the user being masqueraded as.',
  `course_id` bigint(20) DEFAULT NULL COMMENT 'Foreign key in course_dim for the course that owned the page requested. Set to NULL if not applicable.',
  `root_account_id` bigint(20) DEFAULT NULL COMMENT 'Foreign key in account_dim for the root account on which this request was made.',
  `course_account_id` bigint(20) DEFAULT NULL COMMENT 'Foreign key in account_dim for the account the associated course is owned by.',
  `quiz_id` bigint(20) DEFAULT NULL COMMENT 'Foreign key in quiz_dim if the page request is for a quiz, otherwise NULL.',
  `discussion_id` bigint(20) DEFAULT NULL COMMENT 'Foreign key in discussion_dim if page request is for a discussion, otherwise NULL.',
  `conversation_id` bigint(20) DEFAULT NULL COMMENT 'Foreign key in conversation_dim if page request is for a conversation, otherwise NULL.',
  `assignment_id` bigint(20) DEFAULT NULL COMMENT 'Assignment foreign key if page request is for an assignment, otherwise NULL.',
  `url` longtext COMMENT 'URL which was requested.',
  `user_agent` longtext COMMENT 'User agent header received from the users browser/client software.',
  `http_method` varchar(256) DEFAULT NULL COMMENT 'HTTP method/verb (GET, PUT, POST etc.) that was sent with the request.',
  `remote_ip` varchar(256) DEFAULT NULL COMMENT 'IP address that was recorded from the request.',
  `interaction_micros` bigint(20) DEFAULT NULL COMMENT 'Total time required to service the request in microseconds.',
  `web_application_controller` varchar(256) DEFAULT NULL COMMENT 'The controller the Canvas web application used to service this request.',
  `web_applicaiton_action` varchar(256) DEFAULT NULL COMMENT 'Controller the Canvas web application used to service this request. (There is a typo in the field name, in order to minimize impact, this will be changed in a future version of Canvas Data.)',
  `web_application_context_type` varchar(256) DEFAULT NULL COMMENT 'Containing object type the Canvas web application used to service this request.',
  `web_application_context_id` varchar(256) DEFAULT NULL COMMENT 'Containing object''s ID the Canvas web application used to service this request.',
  `real_user_id` bigint(20) DEFAULT NULL COMMENT 'If the request was processed by one user masquerading as another, then this column contains the real user ID of the user.',
  `session_id` varchar(256) DEFAULT NULL COMMENT 'ID of the user''s session where this request was made.',
  `user_agent_id` bigint(20) DEFAULT NULL COMMENT '(Not implemented) Foreign key to the user agent dimension table.',
  `http_status` varchar(10) DEFAULT NULL COMMENT 'HTTP status of the request.',
  `http_version` varchar(256) DEFAULT NULL COMMENT 'HTTP protocol version.'
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COMMENT='Pageview requests';
```
* Import Data:
  In the query, we can use

```
load data local infile '<filepath\\filename.txt>' into table <tablename>
fields terminated by '<DataSeperation>' COMMENT 'The separation character between each data in a row of the text file'
enclosed by '"' COMMENT 'View the data included in the double quotes as a single item'
lines terminated by '<LineSeperation>' COMMENT 'The separation character between each line of the text file'
```

To load data into requests table, For example:

```
load data local infile 'C:\\Users\\MyUsername\\Downloads\\requests-sample.txt' into table requests 
fields terminated by '\t'
enclosed by '"'
lines terminated by '\n'
```
* Use Python to load data

  Some time, the data we want to import wasn't in the format that we can easy import just use SQL. Thus we may need first use Python to deal with it.

  To use MySQL function in Python, we need to first import pymysql lib which can be downloaded here: https://pypi.python.org/pypi/PyMySQL

  Then we need to extract and copy the folder pymysql into the Python Lib folder e.g
  (D:\\Python\\Lib)

  Now we can import and use it in Python program.
```
import csv
import pymysql 
import datetime

#Load text file into list with CSV module
with open('C:/Users/alari/Desktop/taxi-sample.txt', 'rt') as f:
	reader = csv.reader(f, delimiter = ',', skipinitialspace=True)
	lineData = list()
	cols = next(reader)

	for line in reader:
		if line != []:
			lineData.append(line)

#Connect with database
cnx = pymysql.connect(user = 'root', password = '',
						  host = '127.0.0.1',
						  database = 'canvas_data')
cursor = cnx.cursor()

#Writing Query to insert data
query = ("INSERT INTO taxi_gps "
		 "(Taxi_ID, longitude, latitude, speed, angle, time_stamp, occupied, unknow_first, unknow_second, unknow_third) "
		 "VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s)")

#Change every item in the sub list into the correct data type and store it in a directory
for i in range(len(lineData)):
	taxi = (lineData[i][0], float(lineData[i][1]), float(lineData[i][2]), float(lineData[i][3]), float(lineData[i][4]), lineData[i][5], int(lineData[i][6]), int(lineData[i][7]), lineData[i][8], lineData[i][9])
	cursor.execute(query, taxi) #Execute the Query

#Commit the query
cnx.commit()
cnx.close()
```
  
