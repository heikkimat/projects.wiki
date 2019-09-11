# Esivalmistelut

PostgreSQL asennus

Heroku-tili

VSCode

Git

Heroku CLI

# Kehitysympäristön valmistelu

### VSCoden Komentorivillä:

`cd feedback-app`

`pip install pipenv`

`pipenv shell` -> Pipfile

`pipenv install flask`

`pipenv install psycopg2`  (database adapter)

`pipenv install psycopg2-binary` 

`pipenv install flask-sqlalchemy` (abstract layer to sql)

`pipenv install gunicorn` (http server)

Asenna Python (Microsoft) extension for VSCode

Valitse Python interpreter -> `ctrl+shift+p` -> python interpreter -> python 3.7.0 32 bit feedback-app pipenv

# Sovelluksen koodaus

Luo kansiot "templates" ja "static"

Kopioi tiedostot style.css, logo,png, index.html, success.html, app.py

[Koodit](https://github.com/heikkimat/lexus_palaute/)

# Tietokanta

Käynnitä pgadmin (sovellus), luo "lexus" -database postgres-tietokantaan. (avaa tietokanta)

Luo taulukko tietokantaan komentorivillä:

`python`

`>>> from app import db`

`>>> db.create_all()`

`>>> exit()`

Tarkista tietokannasta onko taulukko luotu.

Serverin käynnitys: `python app.py`

Anna palaute web-sivun kautta

Tarkista pgadminilla tallentuiko palaute tietokannan feedback-taulukkoon. _feedback->View/Edit Data->All Rows_

Serverin pysäyttäminen: `ctrl-c`

# Git ja Heroku

### VSCoden komentorivillä:

`git init`

`heroku --version` -> näet onko heroku cli asennettu

`heruku create lexuspalaute` (uniikki nimi!)

`heroku addons:create heroku-postgresql:hobby-dev --app lexuspalaute`

`heroku config --app lexuspalaute`

kopioi DATABASE_URL koodiin app.py -> else ... app.config['SQLALCHEMY_DATABASE_URI'] = '_tähän_'

muuta ENV = '_prod_'

`touch Procfile` -> luodaan Procfile tiedoksi Herokulle miten sovellusta ajetaan

Procfile:een kirjoita rivi: _web: gunicorn app:app_

Luo tiedosto runtime.txt -> kirjoita rivi: _python-3.7.2_ -> herokulle tiedoksi

`pip freeze > requirements.txt` -> requirements.txt tiedosto sisältää tiedot ympäristöstä

`git add . && git commit -m 'Initial deploy'`

`heroku git:remote -a lexuspalaute`

`git push heroku master`

`heroku run python`

`>>> from app import db`

`>>> db.create_all()`

`>>> exit()`

# Testaus

[sovellus Herokussa](https://lexuspalaute.herokuapp.com/)

Anna palaute

Tarkastele tietokantaa:

> `heroku pg:psql --app lexuspalaute` -> otetaan yhteys herokun tietokantaan (huom path tulee olla kunnossa)

> `SELECT * FROM feedback`

tai 

> avaa Heroku dashboardissa sovellus -> postgresql -> Data Clips -> Tee haku

# GitHub repository

Luo uusi repository GitHubissa

### VSCoden komentorivillä:

`git remote add origin https://github.com/heikkimat/lexus_palaute.git`

`git push -u origin master`


***

# Ref:

[Build & Deploy A Python Web App | Flask, Postgres & Heroku](https://www.youtube.com/watch?v=w25ea_I89iM)

[Why pipenv?](https://opensource.com/article/18/2/why-python-devs-should-use-pipenv)