setup the canvas database using the code at https://github.com/jamesjonesmath/canvancement/tree/master/canvas-data
```
git clone git@github.com:harrywang/canvancement.git
cd canvancement/canvas-data/mysql/
```
There are three files in the folder:
- create_canvas_data.sql: this file creates the database canvas_data and the tables
- create_canvas_data_comments.sql: this file does the same thing as create_canvas_data.sql but adds comments for each column - import.sh: this file is used to load the data into the database

Use create_canvas_data_commnets.sql to create the database, which has 64 tables: 
to show total tables run `USE canvas_data; SHOW TABLES; SELECT FOUND_ROWS();`

one special table named "versions" was created to keep track of the versions of raw data. It specifies that only 'requests' table is incremental. This table is used in 'import.sh'.