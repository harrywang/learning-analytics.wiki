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

The resulting import_cli.sh is shown below (you need to change mysql credentials and may change folder names):

```bash
#!/bin/bash

# START OF CONFIGURATION

# dbname is the name of the Canvas Data database
dbname=canvas_data

# basedir is the directory containing the data files.
# These may be from the CLI tool or files you've manually downloaded
# The names of the files do not depend on the structure of the CLI tool
# It may be a relative path to the current directory or an absolute path
basedir='/home/muhe/dataFiles'

# checksequence queries the database before importing data to see if
# this sequence has already been imported. It mostly applies to
# incremental files like the requests table. It allows you to leave your
# files on the disk without having to extract them or truncate your tables
# It can also be used to pick back up where you left off, although if the
# sequence bombs in the middle, you may need to truncate the offended table
# Note that this relies on a versions table that was created using the
# accompanying SQL script
checksequence=1

# incrementaltables is a comma separated list of the tables that are partial
# and should not have their tables truncated before importing
# If you are using checksequence=1, then it will try to figure this out from
# the database
incrementaltables=requests

# leaveasgzip temporarily extracts the compressed gzip file for importing
# but then removes the uncompressed version after the import
# This is an attempt to save file space
leaveasgzip=1

# sortdata will pipe the data through the sort -u command
# This can have a huge impact on the import process
sortdata=1

# MYSQL is the mysql command that is needed to execute mysql
# You can put items like username and password here, but it is recommended
# that you configure the ~/.my.cnf file instead
MYSQL='mysql --local-infile --user=yourusername --password=yourpassword'

# verbosity controls the logging of messages
# 0 = no logging of messages
# 1 = minimal logging of 1 per file
# 2 = log importing of data into database
# 3 = more verbose logging including decompressing file and truncating tables
# 4 = log little things that probably don't need logged
verbosity=2

# END OF CONFIGURATION


# Create a temporary file to hold all of the files to be considered
# Store only the directory and basenames to allow for both the compressed
# and uncompressed versions to exist
# This file will be created in your systems $TMPDIR folder,
# which is often /tmp or /var/tmp
# The file will be removed if the process successfully completes, but will
# be orphaned if it aborts
tmpfile="$(mktemp)"

# Exclude requests table ( ! -name "*requests*" )
find "${basedir}" -type f -regextype posix-egrep -regex '.*/([0-9]+_)?[a-z_]+-[0-9]{5}-[0-9a-f]{8}(\.gz)?$' ! -name "*requests*" -printf '%h/' -exec basename {} .gz \; | sort -u > "${tmpfile}"


if [ ${checksequence} -eq 1 ]
then
  # Try to fetch the list of incremental tables from the database
  tables=$( ${MYSQL} ${dbname} -sse "SELECT CONCAT_WS(',', table_name) FROM versions WHERE incremental=1" )
  if [ "${tables}" != "" ]
  then
    incrementaltables="${tables}"
  fi
fi

# Initialize some variables
oldtable=""
oldseq=""
hasprocessed=0

# Iterate through the files
for pathname in $(cat "${tmpfile}")
do

  if [ ${verbosity} -gt 0 ]
  then
    echo "Processing ${pathname}"
  fi

  # Split the filename into parts
  dirname=$(dirname "${pathname}")
  filename=$(basename "${pathname}")
  firstpart=$(echo "${filename}" | cut -f1 -d-)
  tablepart=$(echo "${firstpart}" | sed -r "s/^[0-9]+_//")
  seqpart=$(echo "${firstpart}" | grep -Eo "^[0-9]+")
  numidpart=$(echo "${filename}" | cut -f2- -d-)

  # Check to see if the previous table has been processed, if so then update the database
  if [ ${hasprocessed} -eq 1 -a ${checksequence} -eq 1 -a "${oldtable}" != "${tablepart}" -a "$oldseq" != "" ]
  then

    if [ ${verbosity} -ge 4 ]
    then
      echo "Updating sequence number for ${oldtable} to ${oldseq}"
    fi

    $( ${MYSQL} ${dbname} -sqe "UPDATE versions SET version = ${oldseq} WHERE table_name = '${oldtable}'" )
    hasprocessed=0
  fi

  process=1

  # Get the last version imported
  if [ ${checksequence} -eq 1 -a "$seqpart" != ""  ]
  then

    if [ ${verbosity} -ge 4 ]
    then
      echo "Checking for previously saved version of ${tablepart}"
    fi

    extseq=$( ${MYSQL} ${dbname} -sse "SELECT IFNULL(version,0) FROM versions WHERE table_name='${tablepart}'" )
    if [ "${extseq}" == "" -o ${extseq} -ge $seqpart ]
    then
      process=0
    fi
  fi

  # Process this file
  if [ ${process} -eq 1 ]
  then
    removefile=0
    datafile="${dirname}/${filename}"
    if [ ! -f "${datafile}" ]
    then
      # There is no already-extracted file
      if [ -f "${datafile}.gz" ]
      then
        # There is a gzipped version

        if [ ${verbosity} -ge 3 ]
        then
          echo "Uncompressing ${filename}"
        fi

        if [ ${leaveasgzip} -eq 1 ]
        then
          # Extract it, but plan on removing it later
          gzip -dc "${datafile}.gz" > "${datafile}"
          if [ ${sortdata} -eq 1 ]
          then
            sort -u -o "${datafile}" "${datafile}"
          fi
          removefile=1
        else
          # Extract it and leave it extracted
          gzip -d "${datafile}.gz"
          if [ ${sortdata} -eq 1 ]
          then
            sort -u -o "${datafile}" "${datafile}"
          fi
        fi
      fi
    fi

    # Check to see if this is an incremental table
    partial=0
    if [ "x${incrementaltables/$tablepart}" != "x${incrementaltables}" ]
    then
      partial=1
    fi

    # If it is incremental or the previous file used the same table,
    # then don't truncate it first, but do an append instead
    if [ ${partial} -eq 0 -a "${oldtable}" != "${tablepart}" ]
    then

      if [ ${verbosity} -ge 3 ]
      then
        echo "Truncating ${tablepart}"
      fi

      ${MYSQL} ${dbname} -sqe "TRUNCATE ${tablepart}"

    fi
    # Load the data into the table

    if [ ${verbosity} -ge 2 ]
    then
      echo "Loading ${filename} into ${tablepart}"
    fi

    ${MYSQL} ${dbname} -sqe "LOAD DATA LOCAL INFILE '${datafile}' INTO TABLE ${tablepart}"

    hasprocessed=1
    # Remove the uncompressed version if needed
    if [ ${removefile} -eq 1 ]
    then

      if [ ${verbosity} -ge 4 ]
      then
        echo "Removing uncompressed version of ${datafile}"
      fi

      rm "${datafile}"
    fi

  fi

  # Update the previous table and sequence data
  oldtable=${tablepart}
  oldseq=${seqpart}

done

# Update the sequence on the final file if necessary
if [ ${hasprocessed} -eq 1 -a ${checksequence} -eq 1 -a "${oldtable}" != "" -a "$oldseq" != "" ]
then

  if [ ${verbosity} -ge 4 ]
  then
    echo "Updating sequence number for ${oldtable} to ${oldseq}"
  fi

  $( ${MYSQL} ${dbname} -sqe "UPDATE versions SET version = ${oldseq} WHERE table_name = '${oldtable}'" )
fi

# Remove the list of files
rm "${tmpfile}"
```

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

The largest table submission_comment_participant_fact has about 3 million rows and is about 300M in size. 