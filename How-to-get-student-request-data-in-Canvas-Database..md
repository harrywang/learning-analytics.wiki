### 1.Get Teachers' user_id 

First, we need the information about how many teachers are enrolled in these two classes. 

From the table “requests_16FMISY261” and “requests_16FMISY262”, we know the course_id of these two courses are “250000001331906” and “250000001328693”. Using these two course_id, we can find teachers’ user_id in these two courses from table “enrollment_dim”.
    
    SELECT course_id, user_id FROM enrollment_dim
    where type = 'TeacherEnrollment' and course_id
    in (250000001331906, 250000001328693);


The result is shown in the following table:


![Table1](http://fmn.rrfmn.com/fmn078/20170127/2255/original_SQr0_9199000be1721e83.jpg)

We can see that, for course MISY261 (course_id: 250000001331906), there were two distinct teachers enrolled, and for course MISY262 (course_id: 250000001328693), there were 3 distinct teachers enrolled.

### 2.Check the information of the teachers.

From the table prof_course_all established before, we can further know the name of these teachers. Run the command below:

    SELECT course_id, user_id, course_name,pname 
    FROM prof_course_all.sql where course_id in 
    (250000001331906, 250000001328693);

The result is shown in the following table:

![Table_2](http://fmn.rrimg.com/fmn074/20170127/2255/original_w7vR_abda0006a28d1e7f.jpg)

### 3.Get students' request records

Then, we’ll find the students' request in these two courses. Run the following commands:

    SELECT * FROM canvasData.requests_16FMISY261
    where user_id not in (-276220973051192422, 
    -352166822008946758);

    SELECT * FROM canvasData.requests_16FMISY262 
    where user_id not in (-276220973051192422, 
    471132417000353083, -352166822008946758);

We can have the two tables given in Excel. Following is a briefly description of the tables:

![Table_3](http://fmn.xnpic.com/fmn072/20170127/2305/original_Lg4F_c5c20007e72d1e84.jpg)

### 4.More inspection about the students' request data

Then, we can check whether there are other testing accounts by counting the records' number for each user_id to exclude the useless records. Run the command:

    SELECT user_id, count(*) FROM 16fmisy261
    group by user_id order by count(*) asc;

    SELECT user_id, count(*) FROM 16fmisy262
    group by user_id order by count(*) asc;

Part of the result is shown below:

![Table_4](http://fmn.rrimg.com/fmn073/20170127/2320/original_EYpE_bd3100004ded1e7f.jpg)

For the users who have only few records, we can find other information to check what is the roles (teachers, students or other) of them.