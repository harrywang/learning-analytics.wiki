Note: The following commands were tested on Ubuntu 14.04.4 LTS (GNU/Linux 4.2.0-27-generic x86_64) and MySQL v5.6.27 for Linux (x86_64)

### Install Canvas Data CLI

for `|` and `>` in Ubuntu commands see: http://sernaonubuntu.wikidot.com/command-line:piping-and-directing-output

- update package resources: `sudo apt-get update`
- run bash `bash` so that up and down arrows can be used to navigate terminal history: http://askubuntu.com/questions/42181/cannot-use-up-down-to-navigate-terminal-history
- install node.js (see: https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions), `-y` means answering yes for any prompts during the installation

```
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y build-essential
```
- Install git: `sudo apt-get install git-core`

- Install Canvas Data CLI using nam: `sudo npm install -g canvas-data-cli`

Or you can clone Canvas Data CLI repo and build the source code (did not work for Harry)
```
sudo git clone https://github.com/instructure/canvas-data-cli.git
cd canvas-data-cli 
sudo make installLocal
```
### Edit Configuration File
- clone Canvas Data CLI repo if not done yet: `sudo git clone https://github.com/instructure/canvas-data-cli.git`
```bash
sudo canvasDataCli sampleConfig
sudo mv config.js.sample config.js
sudo nano config.js
```

### Edit .bashrc to add Canvas Data API Key & Secret

```bash
cd ~
sudo nano .bashrc
```
Add following to the end of the .bashrc file

```
export CD_API_KEY='<KEY>'                                                    
export CD_API_SECRET='<SECRET>'     
```

### Final config.js

```javascript
module.exports = {
  saveLocation: './dataFiles',
  unpackLocation: './unpackedFiles', // if not defined, defaults to 'unpackedFiles'
  apiUrl: 'https://api.inshosteddata.com/api',
  key: process.env.CD_API_KEY, // don't hardcode creds, keep them in environment variables ideally!
  secret: process.env.CD_API_SECRET
}    
```

### Run Canvas Data CLI

```bash
# get config.js file path
cd canvas-data-cli
pwd

# Run Canvas Data CLI
canvasDataCli sync -c /home/muhe/canvas-data-cli/config.js
```

## Import Data to MySQL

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

### 'requests' table needs special treatment
'requests' files contain the clickstream data from Canvas, which are large files. We cannot keep on loading requests data into one single table given the large amount of data. Therefore, we need to exclude loading requests table by revising import_cli.sh file: add `! -name "*requests*"` to the following command: `find "${basedir}" -type f -regextype posix-egrep -regex '.*/([0-9]+_)?[a-z_]+-[0-9]{5}-[0-9a-f]{8}(\.gz)?$' -printf '%h/' -exec basename {} .gz \; | sort -u > "${tmpfile}"`. We will discuss how to load clickstream data in a separate wiki page.

The resulting import_cli.sh is shown below (you need to change mysql credentials and may change folder names): [modified import.sh](https://gist.github.com/harrywang/04be3ca6de9aade86695f0da921731b1)

### Run import_cli.sh
```bash
chmod +x import_cli.sh
./import_cli.sh
```

## Use CRON to automatically sync and import data
A cron task is used to sync new files (if any) from Canvas APIs and import those files to the database everyday at 5am. Note: CRON is a unix, solaris utility that allows tasks to be automatically run in the background at regular intervals by the cron daemon. Crontab (CRON TABle) is a file which contains the schedule of cron entries to be run and at specified times.

### create the crontab.sh file with the following content:
```bash
#!/bin/bash
# Run Canvas Data CLI
canvasDataCli sync -c /home/muhe/canvas-data-cli/config.js

# Run MySQL import
/home/muhe/dataImport/import_cli.sh                                      
```
### create a crontab file using `crontab -e` with the following content.
Note: crontab syntax is `# MIN HOUR DAY MONTH DAYOFWEEK  Command-to-run`, for example, `10 6 * * * date` runs `date` at 6:10 am every day. Note: crontab does not load the environment variables defined in .bashrc file, so we added them in the crontab file.

```bash
# Credentials
CD_API_KEY="<API KEY>"
CD_API_SECRET="<API SECRET>"
MYSQL_USERNAME="<MySQL username>"
MYSQL_PASSWORD="<MySQL password>"

# Cronjob runs at 5am everyday, and the log will be saved to log folder
0 5 * * * /home/muhe/dataImport/crontab.sh > /home/muhe/log/crontab_`date +\%Y\%m\%d_\%H\%M\%S`.log 2>&1
```

### Row counts for all tables
The following SQL query can be used to get all row counts for all tables:
```
SELECT table_name, TABLE_ROWS
     FROM INFORMATION_SCHEMA.TABLES 
     WHERE TABLE_SCHEMA = 'canvas_data';
```
Our dataset as of August 2016 is as follows:
![Total Row Counts](https://cloud.githubusercontent.com/assets/595772/17787918/3b904124-6559-11e6-8706-3fb2cfa6c873.png)

The raw data size information can be found [here](https://gist.github.com/harrywang/3ba86adaf11c9cb536465b705d1e0a10). Requests data is about 20G.