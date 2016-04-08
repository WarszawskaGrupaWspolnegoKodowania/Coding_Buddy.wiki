Przygotowane przez Sylwię P (sylvin1), uzupełniłam tylko kilka rzeczy i uporządkowałam. 

1. Instalowanie postgresql:
`sudo apt-get install postgresql libpg-dev`
bez tego drugiego nie pójdzie instalacja psycopg2

Na Ubuntu 15.04 miałam problem z paczkami libpq-dev - rozwiązanie:
`sudo apt-get remove libpq5`
`sudo apt-get install libpq-dev`


2. Konfiguracja bazy:

* Razem z zainstalowaniem postgresql tworzy się domyślnie użytkownik postgres. Logujemy się na niego:
`sudo su – postgres`
Pyta o hasło, więc podajemy swoje hasło na root-a. 
`sudo su postgres` #u mnie weszło bez myślnika i hasła

* Odpalamy konsolę postgresową:
`psql`

* Tworzymy bazę buddy 
`CREATE DATABASE buddy WITH OWNER = project ENCODING = 'UTF8' TABLESPACE = pg_default LC_COLLATE = 'pl_PL.UTF-8' LC_CTYPE = 'pl_PL.UTF-8' CONNECTION LIMIT = -1 TEMPLATE template0;`

* Tworzymy użytkownika project z hasłem project
`create user project with password 'project';`
grant all privileges on database buddy to project;

* wychodzimy z prompta:
`\q`

* Następnie wylogowujemy się z użytkownika postgres:
`exit`

* Problemy z instalacją psycopg2 pod python3:
http://stackoverflow.com/questions/30539154/why-dont-i-have-permission-to-install-psycopg2-in-a-virtualenv
`apt-get install python3-dev`
`pip install psycopg2==2.6.1`
Paczki które mogą być potrzebne też:
`sudo apt-get install python-pip python-dev libpq-dev postgresql postgresql-contrib`

3. Przypisanie utworzonej bazy buddy do naszego projektu Django
* Wchodzimy w settings/common.py i tam edytujemy słownik DATABASE:

`DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'siis_db',
        'USER': 'project'
        'PASSWORD': 'project',
        'HOST': 'localhost',
        'PORT': '',
    },
}`

* Po zapisaniu zmian w pliku settings.py, przeprowadzamy migrację, która utworzy nam tabele w bazie
` ./manage.py makemigrations`
 `./manage.py migrate`

* Tworzymy super-użytkownika, za pomocą którego będziemy się logować do panelu admina
 `./manage.py createsuperuser `
(podałam: login: test, password: test, ale można podać swoje własne, bo i tak będzie lokalnie)

* Sprawdzamy, czy serwer się odpali 
`./manage.py runserver 0.0.0.0:8000`

W przeglądarce odpalam localhost:8000/admin i loguję się na stworzonego superużytkownika.