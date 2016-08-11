setup the canvas database using the code at https://github.com/jamesjonesmath/canvancement/tree/master/canvas-data
```
git clone git@github.com:harrywang/canvancement.git
cd canvancement/canvas-data/mysql/
```
There are three files in the folder:
- create_canvas_data.sql: this file creates the database canvas_data and the tables
- create_canvas_data_comments.sql: this file does the same thing as create_canvas_data.sql but adds comments for each column - so this file is used.
- import.sh: this file is used to load the data into the database
