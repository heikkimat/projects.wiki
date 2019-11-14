## Database

sudo apt-get install sqlite3

mkdir sensorsDb

cd sensorsDb

sqlite3 sensors.db

sqlite> CREATE TABLE litre_data (timestamp DATETIME,  litres NUMERIC);

sqlite> .table

> litre_data 

sqlite> .exit

  Python:
> 
>  import sqlite3 as lite
>
>  import sys
>
>  con = lite.connect('sensors.db')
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

sqlite3 sensors.db

sqlite> SELECT * FROM litre_data;

> 2019-11-14 09:15:25|0.2
>
> 2019-11-14 09:15:25|0.3
>
> 2019-11-14 09:15:25|1.1

## Data logger

Python code to read sensor and send data to server


## Server API
Flask code to write/read data to/from db.

## Web front end
HTML/JS code to show sensor data in browser.