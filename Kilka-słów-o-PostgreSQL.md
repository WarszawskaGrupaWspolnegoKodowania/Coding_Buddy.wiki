### PostgreSQL

System zarządzania relacyjnymi bazami danych, typu: open-source. PostgreSQL zalicza się do baz typu RDBMS z rozszerzeniami obiektowymi.
Baza ta bazuje na modelu klient/server:
* _Serwer_ – odpowiedzialny za zarządzanie plikami bazy danych, akceptuje nowe połączenia (sesje) od aplikacji klienckich i w ich imieniu wykonuje operacje na plikach z danymi
* _Klient_ – aplikacje chcące wykonać jakieś operacje na bazie danych; klientem może być: program tekstowy, graficzny oraz serwer www

Jeśli klient i serwer znajdują się na różnych maszynach, to komunikują się za pomocą protokołu TCP/IP.
PostgreSQL potrafi obsłużyć równocześnie wiele połączeń od wielu klientów:
* _Postmaster_, to główny proces serwera, przyjmujący połączenia od klientów
* W celu obsługi połączenia, _Postmaster_ tworzy proces potomny, który jest jego wierną kopią (fork)
* Klient i proces potomny, współdziałają ze sobą niezależnie od głównego procesu, czyli _Postmastera_
* Procesy potomne serwera, komunikują się korzystając z pamięci współdzielonej oraz semaforów
* Semafory oraz technika MVCC zapewniają spójność danych, pomimo tego że mogą być równocześnie modyfikowane przez wielu klientów

Gdy połączenie zostaje ustanowione, to klient wysyła zapytanie w formie tekstowej. Całe zapytanie SQL jest wykonywane po stronie serwera.
* Serwer parsuje zapytanie i ustawia je jako zapytanie proste albo złożone. Zapytania proste są wykonywane przez _Executor-a_
* _Rewriter_ zamienia zapytanie na kod niskiego poziomu
* _Planner_ tworzy plan zapytania, tak żeby wykonać zapytanie w jak najbardziej wydajny sposób
* _Executor_ wykonuje plan i zwraca wynik do klienta

By optymalizator był w stanie dokonywać jak najlepszych wyborów i efektywnie skracał czas wykonywania zapytań, baza danych musi zbierać statystyki dotyczące tabel i danych w nich zawartych oraz okresowo przebudowywać indeksy. Za taką analizę odpowiada: _Analyze_, _Vacuum_ i _Demon Autovacuum_ (ostatni automatycznie wykonuje polecenia Analyze oraz Vacumm gdy zawartość tabeli zmienia się znacząco).

**Połączenie do bazy jako administrator**

Podczas instalacji Postgres, tworzony jest użytkownik **postgres** jako administrator.
<pre>
$ sudo su – postgres

$ psql #interaktywny klient postgreSQL, który umożliwia wydawanie tekstowych poleceń (lub z pliku), oglądanie ich wyników
</pre>

<pre>create database myproject; #potrzebujemy stworzyć bazę dla projektu django, zapamiętujemy bo potem ustawimy w settings.py

create user myprojectuser with password ‘password’; # tworzymy też użytkownika, który będzie w interakcji z bazą danych

grant all privileges on database myproject to myuserproject; #nadajemy pełne uprawnienia użytkownikowi do danej bazy

alter user myprojectuser with superuser; #nadajemy użytkownikowi rolę root-a
</pre>

Dla naszej aplikacji proponuję:
<pre>
CREATE ROLE project LOGIN ENCRYPTED PASSWORD 'project' SUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;

CREATE DATABASE buddy_db WITH OWNER = project ENCODING = 'UTF8' TABLESPACE = pg_default LC_COLLATE = 'pl_PL.UTF-8' LC_CTYPE = 'pl_PL.UTF-8' CONNECTION LIMIT = -1 TEMPLATE template0;
</pre>

**Zezwolenia do połączenia do bazy – plik pg_hba.conf**

<pre>
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             all             127.0.0.1/32            trust
# IPv6 local connections:
host    all             all             ::1/128                 trust
</pre>

TYPE – rodzaj połączenia:
* local – z pomocą gniazd plikowych
* host – połączenie TCP/IP

DATABASE – dostęp do jakiej bazy danych:
* all – dostęp do wszystkich baz
* dostęp do jednej lub kilku wypisujemy po przecinku

USER – kto ma mieć dostęp:
* all – dostęp mają wszyscy użytkownicy

ADDRESS – lista maszyn klienckich, które mogą odnosić się do tego wpisu:
* adres źródłowy klienta, podsieć CIDR lub nazwa DNS
* samenet, ta sama podsieć na której dostępny jest serwer

METHOD - metody dostępu:
* trust – zezwala na połączenia każdemu bez podawania hasła
* reject – zawsze odrzuca próbę połączenia
* md5 – logowanie z użyciem hashu md5 z hasła
* ident – pobiera identyfikator użytkownika z systemu operacyjnego i sprawdza, czy jest on zgodny z nazwą podaną przez klienta (tylko dla TCP/IP)
* peer – loguje się do bazy na tego samego użytkownika systemu operacyjnego (tylko dla połączeń lokalnych)

Po zmianach w pliku pg_hba.conf należy powiadomić Postmastera o zmianach, co zrestartuje całą bazę:
* pg_ctl reload
* kill –HUP
* jednak po konsultacjach z kolegą najprościej jest wykonać sudo /etc/init.d/postgresql reload

**PSQL**

Interaktywny klient postgreSQL, który umożliwia wydawanie tekstowych poleceń (lub z pliku), oglądanie ich wyników.
Aby połączyć się do bazy, należy znać nazwę bazy (-d), nazwę lub adres IP maszyny (-h), numer portu TCP (-p), nazwę użytkownika (-U), hasło

<pre> 
psql –d &lt;database&gt; -U &lt;user&gt; -W #W wymusza pytanie o hasło

psql –h &lt;maszyna&gt; -p &lt;port&gt; -U &lt;user&gt; &lt;baza&gt; # połączenie sieciowe przez TCP/IP; jeśli jakiś argument nie należy do żadnej opcji, to uznawany jest na nazwę bazy danych lub nazwę użytkownika jeśli nazwa bazy została już podana
</pre>

Na kliencie psql można:
* listować bazy danych _\l_
* przełączać połączenia do nowej bzy danych _\c &lt;database&gt;_
* listować tabele, sekwencje i widoki _\d_
* listować z dodatkowymi informacjami _\d+_
* sprawdzać opis tabel _\d &lt;tabela&gt;_
* listować użytkowników i ich role _\du_
* wykonywać jeszcze raz to samo polecenie _\g_ 
* wykonywać jeszcze raz to samo polecenie i zapisywać wynik do pliku _\g /tmp/plik_
* przekierowywać wszystkie wyniki do pliku _\o /tmp/plik_
* wykonywać polecenia z pliku _\i /tmp/plik.sql_
* wyświetlać czas wykonywania poleceń _\timing_
* zakończyć pracę _\q_
* wyświetlić pomoc _\?_
* wyświetlić składnie danego polecenia SQL _\h SELECT_

**Zarządzanie i uprawnienia**

Zarządzanie uprawnieniami użytkowników odbywa się poprzez role. Rola może być postrzegana jako pojedynczy użytkownik albo grupa użytkowników.
Rola może być właścicielem obiektów bazy danych i może przypisywać uprawnienia do tych obiektów innym rolom.

* Tworzenie roli

<pre>create role &lt;rola&gt; with password ‘haslo’; # opcje podawane po with są opcjonalne </pre>

* Usuwanie roli

<pre>drop role &lt;rola&gt;;</pre>

**Zarządzanie i uprawnienia** 

Zarządzanie uprawnieniami użytkowników odbywa się poprzez role. Rola może być postrzegana jako pojedynczy użytkownik albo grupa użytkowników.
Rola może być właścicielem obiektów bazy danych i może przypisywać uprawnienia do tych obiektów innym rolom.
* Tworzenie roli
<pre>create role &lt;rola&gt; with password ‘haslo’; # opcje podawane po with są opcjonalne</pre>

* Usuwanie roli
<pre>drop role &lt;rola&gt;;</pre>

* Tworzenie roli zawierającej inne role

<pre>
create role &lt;nowa_rola&gt;;

grant sales &lt;nowa_rola&gt; to &lt;rola&gt;;
</pre>

* Odebranie roli danemu użytkownikowi

<pre>
revoke &lt;rola&gt; from &lt;user&gt;;
</pre>

**W postgreSQL można:**

* wykonywać pełne kopie bazy jako plik binarny

<pre>
sudo su – postgres

pg_dump buddy –f &lt;nazwa pliku&gt;.&lt;rozszerzenie&gt;
</pre>

* wgrywać plik do bazy

<pre>
sudo su – postgres

createdb –T template0 &lt;nazwa bazy&gt;

pv &lt;plik dump&gt; | pg_restore –d &lt;nazwa bazy&gt;
</pre>

* Tworzenie roli zawierającej inne role

<pre>
create role &lt;nowa_rola&gt;;

grant sales &lt;nowa_rola&gt; to &lt;rola&gt;;
</pre>

* Odebranie roli danemu użytkownikowi

<pre>
revoke &lt;rola&gt; from &lt;user&gt;;
</pre>

**Inne możliwości**

W postgreSQL można:
* wykonywać pełne kopie bazy jako plik binarny

<pre>
sudo su – postgres

pg_dump buddy –f &lt;nazwa pliku&gt;.&lt;rozszerzenie&gt;

</pre>

* wgrywać plik do bazy

<pre>
sudo su – postgres

createdb –T template0 &lt;nazwa bazy&gt;

pv &lt;plik dump&gt; | pg_restore –d &lt;nazwa bazy&gt;
</pre>