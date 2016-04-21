# Uruchamianie przy pomocy dockera

## Instalacja Dockera

https://docs.docker.com/linux/ - Zmieńcie sobie wersje instalacji na odpowiadającą waszemu systemowi.
Zróbcie tylko `step_one` (chyba, że chcecie coś więcej się pouczyć o dockerze)

## Właściwe uruchomienie dockera

W zasadzie to odbywa się to bardzo prosto. Należy uruchomić `Docker Quickstart Terminal`, a w nim wejść do katalogu z Coding_Buddy. Potem uruchamiamy poniższe polecenia:

    $ cd Coding_Buddy
    $ docker-compose -f dev.yml build
    $ docker-compose -f dev.yml up

## Pierwsze uruchomienie aplikacji

W zasadzie teraz aplikacja powinna już chodzić, ale nie ma jeszcze migracji ani superadmina. Żeby sprawdzić pod jakim adresem chodzi należy wykonać poniższą operację:

    $ docker-machine ip
    192.168.99.100

W moim przypadku polecenie zwróciło adres `192.168.99.100`, więc aplikacja w trybie developerskim chodzi na adresie `http://192.168.99.100:8000` (należało dopisać port `8000`)

## Uruchomienie migracji i stworzenie superadmina

Jeżeli aplikacja chodzi to możemy podłączyć się do niej przy pomocy dockera, na przykład otwierając basha, lub wykonując polecenia bezpośrednio, tak jakbyśmy byli do niej podłączeni. Robimy to w taki sposób:

    $ docker exec codingbuddy_django_1 python manage.py migrate
    $ docker exec -it codingbuddy_django_1 python manage.py createsuperuser

*UWAGA* - wszystkie polecenia dockera powinny być wykonywane z dockerowej konsoli. Uruchomienie jej odbywa się poprzez uruchomienie programu `Docker Quickstart Terminal`. 