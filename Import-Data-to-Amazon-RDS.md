**Upload File to Server**

    scp [local] username@server:[destination]

**Split Large Data File**

    split -C 1024m -d file file.part_

**MySQL Import**

    mysqlimport 
    --local 
    --user=xxx 
    --password=xxx 
    --host xxx  
    --fields-terminated-by='\t' 
    --compress 
    --lock-tables 
    database table

