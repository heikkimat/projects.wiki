postgreSQL asennus

Heroku-tili

VSCode

Komentorivi:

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

Luo kansiot "templates" ja "static"

Kopioi tiedostot style.css, logo,png, index.html, success.html, app.py

Käynnitä pgadmin (sovellus), luo "lexus" -database postgres-tietokantaan. (avaa tietokanta)

Luo taulukko tietokantaan komentorivillä:

python

`>>> from app import db`

`>>> db.create_all()`

`>>> exit()`

Tarkista tietokannasta onko taulukko luotu.

Serverin käynnitys: `python app.py`

Anna palaute web-sivun kautta

Tarkista pgadminilla tallentuiko palaute tietokannan feedback-taulukkoon. feedback->View/Edit Data->All Rows

Serverin pysäyttäminen: `ctrl-c`






***

[Build & Deploy A Python Web App | Flask, Postgres & Heroku](https://www.youtube.com/watch?v=w25ea_I89iM)

[Why pipenv?](https://opensource.com/article/18/2/why-python-devs-should-use-pipenv)