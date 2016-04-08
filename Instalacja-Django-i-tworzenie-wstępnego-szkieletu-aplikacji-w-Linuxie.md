Intrukcja jest dla Linuxa, w innych systemach będzie trochę inaczej, musicie sami doczytać i wrzucić na wiki, jak ktoś postawi.

**1.Jeśli macie inny system niż Linux, trzeba zainstalować Pythona 3 najpierw**
http://tutorial.djangogirls.org/pl/python_installation/ 
Jeśli już macie Pythona - przejdźcie do pkt 2.

**2. Stworzenie wirtualnego środowiska**
Link do dokumentacji: http://docs.python-guide.org/en/latest/dev/virtualenvs/
Zachęcam do spróbowania przejścia procesu z dokumentacji, żeby nauczyć się ją czytać. Niżej jest ściąga, jeśli komuś się nie uda: 

- Zainstalujcie bibliotekę do tworzenia virtualenva `pip install virtualenv`
- Stwórzcie katalog dla projektu mkdir buddy i do niego wejdźcie `cd ściezka/buddy`
- Najpierw sprawdźcie, gdzie jest python 3: `which python3`   ----> wynik to `ścieżka do pythona 3`
- Stwórzcie virtualenv o nazwie buddy i wskażcie mu, żeby używał pythona 3:
`virtualenv -p ścieżka do pythona3 buddy` 
Kiedy pracujecie na projekcie, instalujecie coś do projektu zawsze róbcie to w virtualenvie
Wchodzi się do niego tak: `source venv/bin/activate`. Powinno się pojawić coś w stylu: 
`(buddy)nazwa Twojego komputera/nazwa projektu`
Wychodzi się: `deactivate`

**Zanim przejdziecie do 3go punktu upewnijcie się, że macie aktywny virtualenv!**

**3. Stworzenie projektu przy pomocy cookiecuttera**
- `pip install cookiecutter`
- `cookiecutter https://github.com/pydanny/cookiecutter-django.git`
Name: Buddy
Repo name: Coding_Buddy
Version [0.1.0]: 0.0.1
Timezone: Europe/Warsaw
Description: Application for finding a programmer to code together.
Na opcje whitenoise itd odpowiadamy n, opcja domyślna jest w nawiasie i ona się zapisze po naciśnięciu entera. Jak ktoś ma windowsa, to niech wpisze tam y. 
Domain - puste czyli enter
License: 1 czyli MIT. Ale to i tak można zmienić, więc nieistotne. 

- Wejdźcie do katalogu `requirements` i w pliku `base.txt` zmieńcie django 1.9 na django 1.8.12
- Wejdźcie do katalogu projektu 
- Zainstalujcie zależności z pliku requirements `pip install -r requirements/base.txt`
Wysypie sie Pillow i pewnie psycoq, ale wstepnie sie nie przejmujcie,to nie jest istotny teraz. 

- Trzeba doinstalować paczki: 
`pip install django-allauth
pip install django-extensions
pip install django-debug-toolbar 
pip install django-braces`
Może da się to zrobić jednej komendzie wylistowując, ale ja takiej nie znam
Nie bardzo też rozumiem, czemu one sie nie zainstalowały, bo sa w requirements, wiec powinny, może ktoś wie?

- Konfiguracja bazy danych, wstępnie na sqlite, żeby chociaż lokalnie serwer się odpalił:
W `common.py` zmieńcie potsgresa na sqlite:

kod mi się tu rozjeżdża, więc wklejam link: http://pastebin.com/6XdqvUPj 

jak widzicie `default="postgres:///buddy” `zmieniamy na sqlite: `default="sqlite:///buddy.db"`)

- Jedna z bibliotek została wchłonięta przez django 1.9, a my pracujemy na 1.8, w której trzeba ją zainstalować ręcznie, więc musimy ją zaimportować z innego miejsca. Instalowaliśmy django-braces wyżej przy uźyciu komendy pip.
Wejdźcie do `projekt/user/views.py` i zmieńcie 
`from django.contrib.auth.mixins import LoginRequiredMixin` na :  `from braces.views import LoginRequiredMixin`

- Zobaczcie czy serwer działa:
`./manage.py runserver`
Wychodzi sie ctrl + c
- Zróbcie mu migracje bazy danych, tak jak prosi. 
`./manage.py makemigrations
./manage.py migrate`
- Wejdźcie na `http://127.0.0.1:8000/`  powinna być strona wstępna lokalnie

KONIEC - postawiliśmy szkielet projektu django!



