Note: The following steps were tested on Windows 10 Home 64 bits, MySQL 5.7.15 and MySQL Workbench 6.3.7 CE(x86_64), Python 3.5(32 bit), PyMySQL 0.7.9

### **Create a table in database**
* Choose the database planed to use:
  
  In MySQL Workbench 6.3.7, there are two ways:
  1. find the database you want to use in the left side bar item SCHEMALS and click right button. And then choose the first item: Set as Default Schema.
  2. Type `USE <DATABASENAME>` in the query
* Create a table:
  In the query, for example, we want to create a table named 'requests' using this [script](https://gist.github.com/harrywang/0ba4e8ccb062437505a5927ea1b0b84f).
  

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
* When combining two or more tables, sometime the column in each table that used to combine may not exactly correspond. For example, table A contains course_name while table B contains course_id. If the item is only a few(maybe less than five). You needn't add a column on table A or table B. You can just use
```
(A.course_name = 'first_course_name' and B.course_id = 'first_course_id') or
(A.course_name = 'second_course_name' and B.course_id = 'second_course_id') or
...
```
to finish the combination

* In the taxi table, after observing the data with Taxi_ID 1375707, we can found that the last integer in the row of data may be the occupied while the second last integer should be unknow_first. Because the second last integer usually change within two or three minutes, it is no likely for a passenger just take a taxi for tow or three minutes ride. On the contrary, the last integer often changed more than 10 minutes. Thus, the last integer should be occupied and second last integer should be unknow value. 

* If the data file is very big, then the best choice you have in importing may straightly use MySQL import command. Sometime, the data file may need Pre-processing, then it's not a good idea either loading whole data into your program and then writing to database or loading by lines and import to database line by line. The first method may let you run out of memory and the latter one may cost a large amount time since execute SQL will cost large resource. One of an efficient ways we use is deal with the data and write it to a new file. Then use MySQL import command to load the file.

* When you have to load several files, it's a good choice to not hard code the file name, but you could use this(Python):
```
from sys import argv
script, inputfile, outputfile = argv
tempFile = open("<Output file path>" + outputfile, 'a')
with open('<Input file path>' + inputfile, 'rt') as f:
```
Setting the output file's name and input file's name as inputting value, then you could write a bat file(in Windows) to execute it. Like:
```
...
python C:\Users\alari\Desktop\Query.py 2014-10-24.txt workfile24.txt
python C:\Users\alari\Desktop\Query.py 2014-10-25.txt workfile25.txt
python C:\Users\alari\Desktop\Query.py 2014-10-26.txt workfile26.txt
python C:\Users\alari\Desktop\Query.py 2014-10-27.txt workfile27.txt
python C:\Users\alari\Desktop\Query.py 2014-10-28.txt workfile28.txt
python C:\Users\alari\Desktop\Query.py 2014-10-29.txt workfile29.txt
python C:\Users\alari\Desktop\Query.py 2014-10-30.txt workfile30.txt
python C:\Users\alari\Desktop\Query.py 2014-10-31.txt workfile31.txt
...
pause
```

* When you need to minus the time stamp's hours(e.g change UTC time to local time) you can use:
 ```
select <TableName> date_sub(date_timecolumn, INTERVAL 4 HOUR)
```

* Use python to download all files from a single HTML page

While downloading the requests data, we need to login a single webpage and click every download button about requests. It could be very annoying. A better way to finish this is to write a script that could automatically download all files for us.

```
import re
import requests
from bs4 import BeautifulSoup

#Open the dowladed source code of HTML file
with open('C:/Users/alari/Desktop/CanvasData.html', 'r') as myfile:
    html = myfile.read()

#Save the html file content in to a BeautifulSoup(Third module) object
soup = BeautifulSoup(html)

#Find the tag <a> in HTML source file
for i in soup.find_all('b'):
	if (i.text == 'requests'):
		for j in i.next_sibling.find_all('a'):
			#Get UEL and wirte the content into a local file 
			url = j.get('href')
			filename = 'D:/Data/Requests/'
			filename += url.split("%22")[1]
			r = requests.get(url, stream = True)
			with open(filename, "wb") as f:
				for chunk in r.iter_content(chunk_size = 1024):
					if chunk:
						f.write(chunk)
```

* Use Python to get local filename
  After download the files, if we want to check whether we have downloaded all of them, we can compare filename in web and the filename of files that we have downloaded. To do this, we can get the local filename by:
```
import glob
listing = glob.glob("fileDirectoryPath/*.fileFormat")
```
* UD actual calendar

2014 Fall Semester: 08/26/2014 - 12/16/2014

2015 Spring Semester: 02/09/2015 - 06/01/2015

2015 Fall Semester: 09/01/2015 - 12/23/2015

2016 Spring Semester: 02/08/2016 - 05/31/2016

2016 Fall Semester: 08/30/2016 - 12/21/2016

* Actual Input Data

2014 Fall Semester: 06/26/2014 - 2/16/2015

2015 Spring Semester: 12/09/2014 - 08/01/2015

2015 Fall Semester: 07/01/2015 - 02/23/2016

2016 Spring Semester: 12/08/2015 - 07/31/2016

2016 Fall Semester: 06/30/2016 - 02/21/2017

* Generating 2016 Fall semester treatment table:
```
select roster.*, assignment_dim.title, IFNULL(convert_tz (assignment_dim.due_at, 'UTC','US/Eastern') , "") due_at, IFNULL(convert_tz (submission_dim.submitted_at, 'UTC','US/Eastern'), "") submitted_at, ifnull(timestampdiff(hour, submission_dim.submitted_at, assignment_dim.due_at) / 24, "") submit_time_before_due
from roster, assignment_dim, submission_dim 
where ((roster.Course = '16F-MISY262' and assignment_dim.course_id = 250000001328693)
or  (roster.Course = '16F-MISY261' and assignment_dim.course_id = 250000001331906 ))
and submission_dim.user_id = roster.id_in_canvas and submission_dim.assignment_id = assignment_dim.id
```

* Draw 2015 Fall & Spring submission table
```
select * from assignment_dim, course_term where assignment_dim.course_id = course_term.course_id and (course_term.course_sis_source_id like "15S-%"
																									  or course_term.course_sis_source_id like "15F-%")
```
Total: 17007 rows
Not null in due_at and unlock_at: 3289 rows

```
select assignment_dim.*, timestampdiff(hour, assignment_dim.unlock_at, assignment_dim.due_at) / 24 duration, submission_dim.submitted_at
from assignment_dim, course_term, submission_dim where assignment_dim.course_id = course_term.course_id and (course_term.course_sis_source_id like "15S-%"
																									  or course_term.course_sis_source_id like "15F-%")
																								and (due_at is not null and unlock_at is not null)
                                                                                                and (timestampdiff(hour, assignment_dim.unlock_at, assignment_dim.due_at) / 24 <=5)
                                                                                                and (timestampdiff(hour, assignment_dim.unlock_at, assignment_dim.due_at) / 24 >=3)
                                                                                                and submission_dim.assignment_id = assignment_dim.id
```

Submission of 15 Fall and Spring, not null in unlock_at, due_at: 23208 rows
Not null in submitted_at, unlock_at, due_at: 12945 rows

About the requests tables importing, since the requests table are not aligned by date and we need to arrange it with semester, so we can use a python program to help us finish it:
```
import glob
from shutil import copyfile
listing = glob.glob("D:\\Data\\Requests\\*")
listing_gz = glob.glob("D:\\Data\\Requests\\*.gz")
Requests_2016_F = list()
Requests_2015_F = list()
Requests_2014_F = list()
Requests_2016_S = list()
Requests_2015_S = list()
for item in listing:
	if item not in listing_gz:
		with open(item) as f:
			content = f.readline()
			date = content.split("\t")[1]
			year = int(date.split("-")[0])
			month = int(date.split("-")[1])
			day = int(date.split("-")[2].split(" ")[0])
			if year == 2014:
				if (month == 6 and day >= 26) or (month > 8):
					Requests_2014_F.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2014F\\" + item.split("\\")[-1])
				if (month == 12 and day >= 9):
					Requests_2015_S.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2015S\\" + item.split("\\")[-1])
			elif year == 2015:
				if (month == 1 and day >= 1) or (month == 2 and day <= 16):
					Requests_2014_F.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2014F\\" + item.split("\\")[-1])
				if (month < 8) or (month == 8 and day == 1):
					Requests_2015_S.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2015S\\" + item.split("\\")[-1])
				if (month > 6):
					Requests_2015_F.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2015F\\" + item.split("\\")[-1])
				if (month == 12 and day >= 8):
					Requests_2016_S.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2016S\\" + item.split("\\")[-1])
			elif year == 2016:
				if (month < 2) or (month == 2 and day <= 23):
					Requests_2015_F.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2015F\\" + item.split("\\")[-1])
				if (month < 8):
					Requests_2016_S.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2016S\\" + item.split("\\")[-1])
				if (month > 6):
					Requests_2016_F.append(item)
					#copyfile(item, "C:\\Users\\alari\\Desktop\\2016F\\" + item.split("\\")[-1])
			elif year == 2017:
				Requests_2016_F.append(item)
				#copyfile(item, "C:\\Users\\alari\\Desktop\\2016F\\" + item.split("\\")[-1])
for item in Requests_2015_F:
	s = "load data local infile 'D:\\\\Data\\\\Requests\\\\" + item.split("\\")[-1] + "' into table 2015_Fall_requests fields terminated by '\\t' enclosed by '\"' lines terminated by '\\n';"
	print(s)
``` 

Then we can copy the result to MySQL workbench.

* Get assignments' information whose duration between unlocked date and due date is less than three or more than fourteen.
```
select assignment_dim.*, timestampdiff(hour, assignment_dim.unlock_at, assignment_dim.due_at) / 24 duration
from assignment_dim, course_term where assignment_dim.course_id = course_term.course_id and (course_term.course_sis_source_id like "15S-%"
																									  or course_term.course_sis_source_id like "15F-%")
																								and (due_at is not null and unlock_at is not null)
                                                                                                and (timestampdiff(hour, assignment_dim.unlock_at, assignment_dim.due_at) / 24 < 3)

```
```
select assignment_dim.*, timestampdiff(hour, assignment_dim.unlock_at, assignment_dim.due_at) / 24 duration
from assignment_dim, course_term where assignment_dim.course_id = course_term.course_id and (course_term.course_sis_source_id like "15S-%"
																									  or course_term.course_sis_source_id like "15F-%")
																								and (due_at is not null and unlock_at is not null)
                                                                                                and (timestampdiff(hour, assignment_dim.unlock_at, assignment_dim.due_at) / 24 > 14)

```

* Change the MISY262_11022016_long to MISY262_11022016_wide

```
TITLE =  '"",canvas_id, SIS_User_ID, Course, Section,'\
         ' Treatment, id_in_canvas, hw1_title, hw1_due_at, hw1_submitted_at, '\
         'hw1_submit_time_before_due, hw1_affected, '\
         'hw2_title, hw2_due_at, hw2_submitted_at, '\
         'hw2_submit_time_before_due, hw2_affected, '\
         'hw3_title, hw3_due_at, hw3_submitted_at, '\
         'hw3_submit_time_before_due, hw3_affected, '\
         'hw4_title, hw4_due_at, hw4_submitted_at, '\
         'hw4_submit_time_before_due, hw4_affected, '\
         'hw5_title, hw5_due_at, hw5_submitted_at, '\
         'hw5_submit_time_before_due, hw5_affected\n'

PATH = 'C:/Users/alari/Desktop/'

#Read file and store the data into a list
with open(PATH + 'MISY262_11022016 long.csv', 'rt') as f:
	lineData = f.readlines()
	
FinalData = list() #The list store the final result
for i in range(1, len(lineData)):
	ExistRecord = False

	#The algorithm is from begin to end, so if there is a data whose SIS_User_ID
	#is same as the previous record, then it must had been handled before, so we
	#just igonre them
	for j in range(i):
		if lineData[i].split(',')[2] == lineData[j].split(',')[2]:
			ExistRecord = True
			break
	#If this SIS_User_ID hasn't appear before, then it is a new record, we should
	#add it to the FinalData
	if ExistRecord == False:
		for j in range(i, len(lineData)):
			if j == i:
				tempList = ''
				for k in range(len(lineData[i].split(',')) - 1):
					if k != 11:
						tempList += lineData[i].split(',')[k]
						tempList += ','
				tempList += lineData[i].split(',')[len(lineData[i].split(','))- 1]
				FinalData.append(tempList)
				FinalData[len(FinalData) - 1] = FinalData[len(FinalData) - 1][0:-1]
			#Search the after data to see if there is any record possesses the same 
			#SIS_USER_ID, if there is add them to the same line
			elif lineData[j].split(',')[2] == lineData[i].split(',')[2]:
				if i == 2:
					print(FinalData)
				for k in range(7, len(lineData[j].split(',')) - 1):
					if k != 11:
						FinalData[len(FinalData) - 1] = FinalData[len(FinalData) - 1] + "," + lineData[j].split(',')[k]
				#Need to get rid of '/n'
				FinalData[len(FinalData) - 1] = FinalData[len(FinalData) - 1] + "," + lineData[j].split(',')[len(lineData[j].split(',')) - 1][0:-1]


with open(PATH + 'MISY262_11022016 wide.csv', 'w') as f:
	f.write(TITLE)
	for item in FinalData:
		if item.strip() != '':
			f.write("%s\n" % item)

```

* Assignment Submission Summary

```
import statistics

HOMEWORKS = 5
TITLE = 'Assignments, Days of intervention prior to the deadline,'\
        '"", N, Min, Mean, Max, Std. Dev\n'

PATH = 'C:/Users/alari/Desktop/'

#Read file and store the data into a list
with open(PATH + 'MISY262_11022016 long.csv', 'rt') as f:
	lineData = f.readlines()
	
FinalData = list() #The list store the final result
for i in range(1, len(lineData)):
	ExistRecord = False

	#The algorithm is from begin to end, so if there is a data whose SIS_User_ID
	#is same as the previous record, then it must had been handled before, so we
	#just igonre them
	for j in range(i):
		if lineData[i].split(',')[2] == lineData[j].split(',')[2]:
			ExistRecord = True
			break
	#If this SIS_User_ID hasn't appear before, then it is a new record, we should
	#add it to the FinalData
	if ExistRecord == False:
		for j in range(i, len(lineData)):
			if j == i:
				tempList = ''
				for k in range(len(lineData[i].split(',')) - 1):
					if k != 11:
						tempList += lineData[i].split(',')[k]
						tempList += ','
				tempList += lineData[i].split(',')[len(lineData[i].split(','))- 1]
				FinalData.append(tempList)
				FinalData[len(FinalData) - 1] = FinalData[len(FinalData) - 1][0:-1]
			#Search the after data to see if there is any record possesses the same 
			#SIS_USER_ID, if there is add them to the same line
			elif lineData[j].split(',')[2] == lineData[i].split(',')[2]:
				for k in range(7, len(lineData[j].split(',')) - 1):
					if k != 11:
						FinalData[len(FinalData) - 1] = FinalData[len(FinalData) - 1] + "," + lineData[j].split(',')[k]
				#Need to get rid of '/n'
				FinalData[len(FinalData) - 1] = FinalData[len(FinalData) - 1] + "," + lineData[j].split(',')[len(lineData[j].split(',')) - 1][0:-1]

minValue = 0.0
maxValue = 0.0
Submitted_Before_Due_HW_Treatment = [[] for i in range(HOMEWORKS)]
Submitted_Before_Due_HW_Control = [[] for i in range(HOMEWORKS)]
for i in range(len(FinalData)):
	for j in range(HOMEWORKS):
		if (len(FinalData[i].split(',')) > 10 + 5 * j):
			if FinalData[i].split(',')[5] == '1':
				Submitted_Before_Due_HW_Treatment[j].append(round(float(FinalData[i].split(',')[10 + 5 * j]), 2))
			else:
				Submitted_Before_Due_HW_Control[j].append(round(float(FinalData[i].split(',')[10 + 5 * j]), 2))

with open(PATH + 'Assignment Submission Summary.csv', 'w') as f:
	f.write(TITLE)
	for i in range(HOMEWORKS):
		InterventionDays = '-'
		if i == 0 or i == 1:
			InterventionDays = '-'
		elif i == 2 or i == 3:
			InterventionDays = '3'
		else:
			InterventionDays = '2'
		Num = len(Submitted_Before_Due_HW_Treatment[i])
		maxValue = max(Submitted_Before_Due_HW_Treatment[i])
		minValue = min(Submitted_Before_Due_HW_Treatment[i])
		meanValue = round(statistics.mean(Submitted_Before_Due_HW_Treatment[i]), 2)
		StdevValue = round(statistics.stdev(Submitted_Before_Due_HW_Treatment[i]), 2)
		item = str(i + 1) + ',' + InterventionDays + ',' + 'Treatment,' + str(Num) + ',' +\
		       str(minValue) + ',' + str(meanValue) + ',' + str(maxValue) + ',' + str(StdevValue)
		f.write("%s\n" % item)
		Num = len(Submitted_Before_Due_HW_Control[i])
		maxValue = max(Submitted_Before_Due_HW_Control[i])
		minValue = min(Submitted_Before_Due_HW_Control[i])
		meanValue = round(statistics.mean(Submitted_Before_Due_HW_Control[i]), 2)
		StdevValue = round(statistics.stdev(Submitted_Before_Due_HW_Control[i]), 2)
		item = str(i + 1) + ',' + InterventionDays + ',' + 'Control,' + str(Num) + ',' +\
		       str(minValue) + ',' + str(meanValue) + ',' + str(maxValue) + ',' + str(StdevValue)
		f.write("%s\n" % item)
		if i == 1:
			Submitted_Before_Due_HW_Treatment_Together = Submitted_Before_Due_HW_Treatment[0] + \
			                                             Submitted_Before_Due_HW_Treatment[1]
			Submitted_Before_Due_HW_Control_Together = Submitted_Before_Due_HW_Control[0] +\
			                                           Submitted_Before_Due_HW_Control[1]
			Num = len(Submitted_Before_Due_HW_Treatment_Together)
			maxValue = max(Submitted_Before_Due_HW_Treatment_Together)
			minValue = min(Submitted_Before_Due_HW_Treatment_Together)
			meanValue = round(statistics.mean(Submitted_Before_Due_HW_Treatment_Together), 2)
			StdevValue = round(statistics.stdev(Submitted_Before_Due_HW_Treatment_Together), 2)
			item = '1&2' + ',' + InterventionDays + ',' + 'Treatment,' + str(Num) + ',' +\
			       str(minValue) + ',' + str(meanValue) + ',' + str(maxValue) + ',' + str(StdevValue)
			f.write("%s\n" % item)
			Num = len(Submitted_Before_Due_HW_Control_Together)
			maxValue = max(Submitted_Before_Due_HW_Control_Together)
			minValue = min(Submitted_Before_Due_HW_Control_Together)
			meanValue = round(statistics.mean(Submitted_Before_Due_HW_Control_Together), 2)
			StdevValue = round(statistics.stdev(Submitted_Before_Due_HW_Control_Together), 2)
			item = '1&2' + ',' + InterventionDays + ',' + 'Control,' + str(Num) + ',' +\
			       str(minValue) + ',' + str(meanValue) + ',' + str(maxValue) + ',' + str(StdevValue)
			f.write("%s\n" % item)

```

* Student's first click time according to the requests table:

```
import csv

with open('C:/Users/alari/Desktop/2016_Fall_requestMISY262.csv', 'rt') as f:
	reader = csv.reader(f, delimiter = ',', skipinitialspace=True)
	lineData = list()
	cols = next(reader)

	for line in reader:
		lineData.append(line)

newData = list()

#*******************First Click Info*******************
for i in range(len(lineData)):
	if lineData[i][13].split('/')[-1][0:4] == "take":
		Addnew = True;
		for j in range(len(newData)):
			if newData[j][0] == lineData[i][5]:
				if newData[j][1] == lineData[i][9]:
					if newData[j][2] > lineData[i][1]:
						newData[j][2] = lineData[i][1]
					Addnew = False

		if Addnew == True:
			newData.append([lineData[i][5], lineData[i][9], lineData[i][1]])

with open('C:/Users/alari/Desktop/2016_Fall_requestMISY262_firstCheckTime.csv', 'w') as f:
	f.write("user_id, quiz_id, timestamp\n")
	for i in range(len(newData)):
 		f.write("%s," % newData[i][0])
 		f.write("%s," % newData[i][1])
 		f.write("%s\n" % newData[i][2])
```

* Does the student check the email to login to canvas:

```
import csv

with open('C:/Users/alari/Desktop/2016_Fall_requestMISY262.csv', 'rt') as f:
	reader = csv.reader(f, delimiter = ',', skipinitialspace=True)
	lineData = list()
	cols = next(reader)

	for line in reader:
		lineData.append(line)

newData = list()
#*********************Conversation Info*******************
for i in range(len(lineData)):
	#if lineData[i][9] == "250000001810740":
		if (len(lineData[i][13].split('&')) > 1 and lineData[i][13].split('&')[1] == "conversation") or\
			(len(lineData[i][13].split('?')) > 1 and lineData[i][13].split('?')[1] == "conversation"):
			Addnew = True
			for j in range(len(newData)):
				if newData[j][0] == lineData[i][5]:
					newData[j][1] = "Yes"
					Addnew = False
			if Addnew == True:
				newData.append([lineData[i][5], "Yes"])
		else:
			Addnew = True
			for j in range(len(newData)):
				if newData[j][0] == lineData[i][5]:
					Addnew = False
			if Addnew == True:
				newData.append([lineData[i][5], "No"])

with open('C:/Users/alari/Desktop/2016_Fall_requestMISY262_ClickOrNot.csv', 'w') as f:
	f.write("user_id, clickLinkOrNot\n")
	for i in range(len(newData)):
 		f.write("%s," % newData[i][0])
 		f.write("%s\n" % newData[i][1])
```

* Change UTC time Local Time
We can use the command:

```
CONVERT_TZ (dt, from_tz,to_tz)
```

However, in Windows, there is no default installed time table, so we should download one from web
URL: http://dev.mysql.com/downloads/timezones.html

Then, we can load it into mysql

```
D:\XAMPP1\mysql\bin> mysql -u root mysql < file_name
```

Then we can use the CONVERT_TZ function

* Counts student click time

```
import csv
from datetime import datetime
from FileOperation import FileOperation

READ_PATH = 'C:/Users/alari/Desktop/assignmentclickrecords_262.csv'
WRITE_PATH = 'C:/Users/alari/Desktop/student_click_info_MISY262.csv'
SUBMISSION_PATH = 'C:/Users/alari/Desktop/new2.csv'


fileOperation = FileOperation(READ_PATH, WRITE_PATH)
fileOperation.ReadFile(',', True)

submission_Info = FileOperation(SUBMISSION_PATH, '')
submission_Info.ReadFile(',', True)

def __datetime(date_str):
	return datetime.strptime(date_str, '%Y-%m-%d %H:%M:%S')

#Student_Click_Info: [user_id, Assignment, click_time, first_click, last_click, Duration]
Student_Click_Info = [[0 for i in range(7)]]
USER_ID = 0
ASSIGNMENT = 1
CLICK_TIME = 2
FIRST_CLICK = 3
LAST_CLICK = 4
DURATION = 5

SubOfStudent = 0

#Clean data
data_List = list()
for i in range(len(fileOperation.GetContent())):
	if fileOperation.GetContent()[i][3] == 'Homework 1':
		if fileOperation.GetContent()[i][2] >= '2016-09-01 00:00:00':
			for j in range(len(submission_Info.GetContent())):
				if fileOperation.GetContent()[i][1] == submission_Info.GetContent()[j][0] and\
					submission_Info.GetContent()[j][2] == '250000005403802':
					if submission_Info.GetContent()[j][1] != 'NULL':
						if fileOperation.GetContent()[i][2] <= submission_Info.GetContent()[j][1]:
							data_List.append(fileOperation.GetContent()[i])
					else:
						if fileOperation.GetContent()[i][2] <= '2016-09-07 23:59:00':
							data_List.append(fileOperation.GetContent()[i])
	elif fileOperation.GetContent()[i][3] == 'Homework 2':
		if fileOperation.GetContent()[i][2] >= '2016-09-08 00:00:00':
			for j in range(len(submission_Info.GetContent())):
				if fileOperation.GetContent()[i][1] == submission_Info.GetContent()[j][0] and\
					submission_Info.GetContent()[j][2] == '250000005403803':
					if submission_Info.GetContent()[j][1] != 'NULL':
						if fileOperation.GetContent()[i][2] <= submission_Info.GetContent()[j][1]:
							data_List.append(fileOperation.GetContent()[i])
					else:
						if fileOperation.GetContent()[i][2] <= '2016-09-14 23:59:00':
							data_List.append(fileOperation.GetContent()[i])
	elif fileOperation.GetContent()[i][3] == 'Homework 3':
		if fileOperation.GetContent()[i][2] >= '2016-09-15 00:00:00':
			for j in range(len(submission_Info.GetContent())):
				if fileOperation.GetContent()[i][1] == submission_Info.GetContent()[j][0] and\
					submission_Info.GetContent()[j][2] == '250000005403804':
					if submission_Info.GetContent()[j][1] != 'NULL':
						if fileOperation.GetContent()[i][2] <= submission_Info.GetContent()[j][1]:
							data_List.append(fileOperation.GetContent()[i])
					else:
						if fileOperation.GetContent()[i][2] <= '2016-09-23 23:59:00':
							data_List.append(fileOperation.GetContent()[i])

for i in range(len(data_List)):
	if data_List[i][1] == Student_Click_Info[SubOfStudent][USER_ID]:
		temp_SubOfStudent = SubOfStudent
		if_Exit = False
		if data_List[i][3] != Student_Click_Info[SubOfStudent][ASSIGNMENT]:
			while data_List[i][1] == Student_Click_Info[temp_SubOfStudent][USER_ID]:
				if data_List[i][3] == Student_Click_Info[temp_SubOfStudent][ASSIGNMENT]:
					if_Exit = True
					break
				else:
					temp_SubOfStudent -= 1
			if if_Exit == True:
				Student_Click_Info[temp_SubOfStudent][CLICK_TIME] += 1
				if data_List[i][2] < Student_Click_Info[temp_SubOfStudent][FIRST_CLICK]:
					Student_Click_Info[temp_SubOfStudent][FIRST_CLICK] = data_List[i][2]
					Student_Click_Info[temp_SubOfStudent][DURATION] = (__datetime(Student_Click_Info[temp_SubOfStudent][LAST_CLICK]) -\
																 __datetime(Student_Click_Info[temp_SubOfStudent][FIRST_CLICK])).days
				if data_List[i][2] > Student_Click_Info[temp_SubOfStudent][LAST_CLICK]:
					Student_Click_Info[temp_SubOfStudent][LAST_CLICK] = data_List[i][2]
					Student_Click_Info[temp_SubOfStudent][DURATION] = round((__datetime(Student_Click_Info[temp_SubOfStudent][LAST_CLICK]) -\
																 __datetime(Student_Click_Info[temp_SubOfStudent][FIRST_CLICK])).total_seconds() / (3600 * 24), 5)
			else:
				Student_Click_Info.append([data_List[i][1], data_List[i][3], 1, data_List[i][2], data_List[i][2], 0])
				SubOfStudent += 1
		else:
			Student_Click_Info[temp_SubOfStudent][CLICK_TIME] += 1
			if data_List[i][2] < Student_Click_Info[temp_SubOfStudent][FIRST_CLICK]:
				Student_Click_Info[temp_SubOfStudent][FIRST_CLICK] = data_List[i][2]
				Student_Click_Info[temp_SubOfStudent][DURATION] = round((__datetime(Student_Click_Info[temp_SubOfStudent][LAST_CLICK]) -\
															 __datetime(Student_Click_Info[temp_SubOfStudent][FIRST_CLICK])).total_seconds() / (3600 * 24), 5)
			if data_List[i][2] > Student_Click_Info[temp_SubOfStudent][LAST_CLICK]:
				Student_Click_Info[temp_SubOfStudent][LAST_CLICK] = data_List[i][2]
				Student_Click_Info[temp_SubOfStudent][DURATION] = round((__datetime(Student_Click_Info[temp_SubOfStudent][LAST_CLICK]) -\
															 __datetime(Student_Click_Info[temp_SubOfStudent][FIRST_CLICK])).total_seconds() / (3600 * 24), 5)
	else:
		Student_Click_Info.append([data_List[i][1], data_List[i][3], 1, data_List[i][2], data_List[i][2],0])
		SubOfStudent += 1

USER_INFO_FILE = 'C:/Users/alari/Desktop/MISY261&262 roster.csv'
fileOperation1 = FileOperation(USER_INFO_FILE, '')
fileOperation1.ReadFile(',', True)

for i in range(len(Student_Click_Info)):
	for j in range(len(fileOperation1.GetContent())):
		if Student_Click_Info[i][0] == fileOperation1.GetContent()[j][-1]:
			Student_Click_Info[i].append(fileOperation1.GetContent()[j][1])
			break

Student_Click_Info_Not_Null = list()

for i in range(len(Student_Click_Info)):
	if len(Student_Click_Info[i]) > DURATION + 1:
		Student_Click_Info_Not_Null.append(Student_Click_Info[i])

Student_Click_Info_Not_Null[0][0] = 'User_id'
Student_Click_Info_Not_Null[0][1] = 'Assignment'
Student_Click_Info_Not_Null[0][2] = "Click_Time"
Student_Click_Info_Not_Null[0][3] = 'First_Click'
Student_Click_Info_Not_Null[0][4] = 'Last_Click'
Student_Click_Info_Not_Null[0][5] = 'Duration'
Student_Click_Info_Not_Null[0][6] = 'SYS_USER_ID'

#Total course assignments
#fileOperation.WriteFile(Student_Click_Info_Not_Null)

#Single assignment
HOMEWORK = 'Homework 3'
with open('C:/Users/alari/Desktop/TEMP.csv', 'w') as f:
	for i in range(len(Student_Click_Info)):
		if Student_Click_Info[i][1] == HOMEWORK and len(Student_Click_Info[i]) > DURATION + 1:
			for j in range(len(Student_Click_Info[i]) - 1):
				f.write("%s," % Student_Click_Info[i][j])
			f.write("%s\n" % Student_Click_Info[i][len(Student_Click_Info[i]) - 1])
```

* FileOperation Class

```
import csv
class FileOperation(object):
	def __init__(self, read_file_path, write_file_path):
		self.content = list()
		self.read_file_path = read_file_path
		self.write_file_path = write_file_path
	
	def ReadFile(self, data_delimiter, skipinitialspace_or_not):
		with open(self.read_file_path, 'rt') as f:
			reader = csv.reader(f, delimiter = data_delimiter, skipinitialspace=skipinitialspace_or_not)
			cols = next(reader)

			for line in reader:
				if line[0] != "":
					self.content.append(line)

	def WriteFile(self, file_content):
		with open(self.write_file_path, 'w') as f:
			for i in range(len(file_content)):
				for j in range(len(file_content[i]) - 1):
					f.write("%s," % file_content[i][j])
				f.write("%s\n" % file_content[i][len(file_content[i]) - 1])

	def GetContent(self):
		return self.content
```

