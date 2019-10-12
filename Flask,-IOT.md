[Python Flask From Scratch - [Part 1] - Getting Started](https://www.youtube.com/watch?v=zRwy8gtgJ1A)

[REST API With Flask & SQL Alchemy](https://www.youtube.com/watch?v=PTZiDnuC86g)

* Flask-koodiin REST API käsittelemään sensoridata ja tallentamaan se tietokantaan
@app.route('/update', methods=['POST'])
def update():
   api_key = request.form['api_key']
   mac = request.form['mac']
   temp = request.form['temp']
   temp2 = request.form['temp2']
   hum = request.form['hum']
   # check if the api key and mac address are correct
   if (api_key == 'API_KEY' and mac == 'MAC_ADDRESS'):
     try:
       t = datetime.now(timezone('Europe/Helsinki'))
       new_temp_hum = TempHum(t, temp, temp2, hum)

       db.session.add(new_temp_hum)
       db.session.commit()

       return th_schema.jsonify(new_temp_hum)
     except: #when temp or hum is not numeric
       abort(400, 'Check the parameters')
   else:
       abort(401, description="Your are not authorized to update db")
* Flask-koodiin sivu, joka lukee tiedot tietokannasta ja esittää ne web-sivulla
* Arduino- koodi, joka mittaa ja lähettää sensoridatan serverille