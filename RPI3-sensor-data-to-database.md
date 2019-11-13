sudo apt-get install sqlite3

mkdir Sensors_Database

cd Sensors_Database

sqlite3 sensorsData.db

sqlite> BEGIN;

sqlite> CREATE TABLE litre_data (timestamp DATETIME,  litres NUMERIC);

sqlite> COMMIT;

sqlite> .table

> litre_data 

sqlite> .quit

>  <Python>
> 
>  import sqlite3 as lite
>
>  import sys
>
>  con = lite.connect('sensorsData.db')
>
>  with con:
>
>    cur = con.cursor() 
>
>    cur.execute("INSERT INTO litre_data VALUES(datetime('now'), 0.2)")
>
>    cur.execute("INSERT INTO litre_data VALUES(datetime('now'), 0.3)")
>
>    cur.execute("INSERT INTO litre_data VALUES(datetime('now'), 1.1)")

sqlite> SELECT * FROM litre_data;