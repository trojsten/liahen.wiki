## Prerekvizity
- postgresql


## Inštalácia
1. Pripravíme si DB.
    ```
    CREATE USER betaliahen with password 'betaheslo';
    ALTER USER betaliahen CREATEDB;
    ALTER USER betaliahen LOGIN;
    CREATE DATABASE liahen OWNER betaliahen;
    ```
1. `git clone ...`
1. `virtualenv -p python2.7 env`
1. `source env/bin/activate`
1. `pip install -r requirements.txt`
1. Zoženieme si dump databázy napr. od Romana. Potom `psql liahen < database_dump.sql`
1. Zmeníme v `page/settings.py` nastavenia pre DB
    ```
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'liahen',
            'USER': 'betaliahen',
            'PASSWORD': 'betaheslo',
            'HOST': 'localhost',
            'PORT': '',
        }
    }
    ```
    todo: upraviť keď Roman rozdelí settingy a pridá podporu .ENV premenných
1.  (ak máme dump databázy z práve nasadenej liahne, spustíme `python manage.py migrate --fake-initial` 
    todo: upraviť, keď sa nasadí na server verzia liahne s aktuálnymi verziami appiek)
1. `python manage.py createsuperuser`
1. `python manage.py runserver`