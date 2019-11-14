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

#!/usr/bin/env python
# -*- coding: utf-8 -*-
#
#  vesisensorit.py
#

import time
import random
import sqlite3
#import RPi.GPIO as GPIO
#GPIO.setmode(GPIO.BOARD)
#GPIO.setup(13, GPIO.IN)                    #QRE1113 input

#return QRE1113 sensor reading
def readQD():
	return random.randrange(0, 3000)
	
# log sensor data on database
def logData (ltr):
	
	conn=sqlite3.connect(dbname)
	curs=conn.cursor()
	
	curs.execute("INSERT INTO litre_data values(datetime('now'), (?))", (ltr))
	conn.commit()
	conn.close()

# main function
def main():
	QRE_prev = 3000
	while True:
		cnt = 0
		start = time.time()
		while True:
			QRE_value = readQD()
			print(QRE_value)
			if (QRE_value < 200 and QRE_prev >= 200): # muutos valkoisesta mustaan
				cnt=cnt+1
			QRE_prev = QRE_value;
			time.sleep(0.01)
			if time.time() - start >= 1: # loop for 1 second
				break
		#logData (ltr)
		print ("Laskuri: " + str(cnt) + " sykäystä/s")
		ltr = cnt/10
		print ("Vedenkulutus: " + str(ltr) + " l/min")
		time.sleep(1)
	
# ------------ Execute program 
main()


## Server API
Flask code to write/read data to/from db.

## Web front end
HTML/JS code to show sensor data in browser.