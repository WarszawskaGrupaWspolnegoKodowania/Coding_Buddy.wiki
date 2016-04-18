## SociallApp - tworzenie Client Id oraz Secret Key

### Google
1. Należy wejść na [konsolę dewelopera](https://console.developers.google.com/)
2. Zalogować się
3. Nastąpi przekierowanie na [konsolę dewelopera](https://console.developers.google.com/apis/library)
4. Należy przejść na `Credentials`
5. Kliknąć w `Create credentials`
6. Wybrać _OAuth Client ID_
7. Następnie wybrać typ aplikacji _Web application_
8. Podajemy:
    * `Name` np. _Coding Buddy_
    * `Authorized JavaScript origins` wpisujemy _http://localhost:8000_
    * `Authorized redirect URIs` wpisujemy _http://localhost:8000/accounts/google/login/callback/_
9. Po wypełnieniu wszystkiego należy kliknąć w przycisk `Create`
10. Utworzy się `client ID` oraz `client secret`
11. Należy przejść do aplikacji *Coding Buddy* do [panelu admina](http://localhost:8000/admin), zalogować się na administratora aplikacji 
12. W `Sites` można zmienić _example.com_ na _localhost:8000_
13. Dodać `Social applications`:
    * `Provider` wybrać _Google_
    * w `Name` wpisać _Google_
    * w `Client id` oraz `Secrest key` skopiować odpowiednią wartość stworzoną w pkt. 10
    * w `Sites` wybrać _localhost:8000`
14. Zapisać
15. Spróbować zalogować się poprzez konto Google do aplikacji _Coding Buddy_

### GitHub
1. Należy wejść na [stronę](https://github.com/settings/applications/new) (zakładka `Developer applications`)
2. Zalogować się do GitHub
3. Wypełnić należy pola:
    * `Applications name` wartością np. _Coding Buddy_
    * `Homepage URL` wartością _http://localhost:8000_
    * 'Authorization callback URL` wartością _http://localhost:8000/accounts/github/login/callback/_
4. Po wypełnieniu wszystkiego kliknąć w `Register application`
4. Utworzy się `client ID` oraz `client secret`
5. Należy przejść do aplikacji *Coding Buddy* do [panelu admina](http://localhost:8000/admin), zalogować się na administratora aplikacji 
6. Postępować analogicznie jak dla *Google* od punktu 13, tylko `Provider` oraz `Name` podać GitHub`

### Facebook (niedokończone)

1. Należy wejść na stronę [do stworzenia app ID](https://developers.facebook.com/docs/opengraph/getting-started)
2. Kliknąć w zielony przycisk <b>Create a new App ID</b>
3. Wyświetli się okno, gdzie należy:
    * w pole `Wyświetl nazwę` wpisać wartość _Coding Buddy_
    * uzupełnić pole `E-mail kontaktowy`
    * zaznaczyć _Tak_ w checkboxie z pytaniem o wersję testową
    * `Which app would you like to create a test version of?` wybrac _localhost:8000_
