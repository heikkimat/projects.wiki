sudo apt-get install sqlite3

mkdir Sensors_Database

cd Sensors_Database

sqlite3 sensorsData.db

sqlite> BEGIN;

sqlite> CREATE TABLE DHT_data (timestamp DATETIME,  temp NUMERIC, hum NUMERIC);

sqlite> COMMIT;

sqlite> .table

DHT_data

sqlite> .quit

Python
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
>    cur.execute("INSERT INTO DHT_data VALUES(datetime('now'), 20.5, 30)")
>
>    cur.execute("INSERT INTO DHT_data VALUES(datetime('now'), 25.8, 40)")
>
>    cur.execute("INSERT INTO DHT_data VALUES(datetime('now'), 30.3, 50)")

sqlite> SELECT * FROM DHT_DATA;