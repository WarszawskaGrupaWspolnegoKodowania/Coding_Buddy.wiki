**PRACA DOMOWA**

Proszę, zróbcie na przyszły poniedziałek **model,** żebyśmy mieli na czym pracować. Przyspieszymy trochę tempo, więc postawcie sobie już **Django, postgresa i projekt, zfrorkujcie repo na GH**. Nie będziemy już tego powtarzać, jeśli ktoś nie zdąży, to sobie zaciągnie repo ze wspólnego po prostu i będziemy szli dalej. 

**WSTĘPNY MODEL**

Zaczniemy pisać model czyli określimy podstawowe “części”, z których będzie składał się model aplikacji  czyli np modele: User, Project, Tag, Groups

Na początek stwórzmy sam model User:

* User będzie dziedziczył po AbstractBaseUser: https://docs.djangoproject.com/en/1.8/topics/auth/customizing/#django.contrib.auth.models.AbstractBaseUser. 

* User ma standardowo pola wymienione tu: https://docs.djangoproject.com/en/1.8/ref/contrib/auth/#django.contrib.auth.models.User

* Możemy do go nadpisać i dołożyć dodatkowe pola np technologies, projects itp
Przykład, na którym możecie bazować: https://docs.djangoproject.com/en/1.8/topics/auth/customizing/#a-full-example

* Pamiętajcie, żeby włączyć relacje z innym modelem, o których mówiliśmy na poprzednim spotkaniu czyli https://docs.djangoproject.com/en/1.8/ref/models/fields/#django.db.models.ForeignKey, one-to-one albo many-to many głównie. 

* Na końcu modelu trzeba dopisać funkcję def __unicode__(self). 
http://stackoverflow.com/questions/1818224/django-use-of-unicode

* Po dodaniu modelu zróbcie migracje
 
Możemy zrobić mega prostą stronę, która będzie pokazywać samych userów, żeby zobaczyć nasz efekt:

* Napiszcie pierwszy widok, który będzie przedstawiał listę userów, nalepiej żeby dziedziczył po class-based-views, będzie prościej: https://docs.djangoproject.com/es/1.8/topics/class-based-views/

* Podłączcie ten widok klasowy pod url, przykład wyżej w linku

* Podłączcie widok z szablonem, żeby w widoku dla każdego obiektu (czyli dwóch stworzonych userów) pokazywały się ich id, username i co dopisaliście w modelu jeszcze albo AbstractBaseUser ma standardowo. 
`{% for object in object_list %}
{{ object.id }} itd
{% endfor %}`

* Wejdźcie do shell_plus

* Dodajcie dwóch userów jakichkolwiek i wyjdźcie z shell

* Odpalcie runserver lokalnie i zobaczcie czy co się wyświetla. Błędów na początku zwykle jest sporo, kwestia przyzwyczajenia w pisaniu kodu :)

* Jak Wam zadziała albo nie zadziała nawet, to wypushujcie commita na **swoją wersję lokalną repo** i potem będziemy na kolejnym spotkaniu omawiać te modele
