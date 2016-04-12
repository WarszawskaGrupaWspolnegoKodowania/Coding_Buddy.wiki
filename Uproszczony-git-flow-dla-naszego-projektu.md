Uproszczony git flow:

* Jeśli jeszcze tego nie zrobiliśmy - wchodzimy do repozytorium na github i klikamy `FORK`
Potem powinno nas przenieść do naszej wersji wspólnego repozytorium (przypiętej do naszego konta)

* Teraz możemy zrobić `git clone` u siebie lokalnie na komputerze. Polecenie to można wydać w konsoli w katalogu gdzie przechowujemy projekty. Będzie to wyglądało mniej więcej tak: `git clone https://github.com/xxxxx/Coding_Buddy.git`

* Potem jeżeli dokonamy jakichś zmian zatwierdzamy je poprzez dodanie odpowiednich plików do gita przez polecenie `git add “nazwa_pliku”`. 

* Następnie trzeba je zatwierdzić przy pomocy polecenie `git commit -m “komentarz co zmieniliśmy”`. Komentarze powinny być krótkie i piszemy je po ang.

* Następnie, żeby zmiany te pojawiły się w repozytorium na githubie (zdalnie), muszą zostać tam wypchnięte. Robimy to poleceniem `git push master origin`

* Wchodzimy z powrotem na github.com do **swojego** repozytorium. Jeżeli widzimy zmiany i chcemy je “zmerge’ować” ze zmianami na głównym wspólnym repozytorium to klikamy `“New Pull Request”`. Tam można skomentować co się konkretnie zmieniło. Jeżeli zarządzający repozytorium tak zadecyduje to może zaakceptować zmiany i pojawią się one we **wspólnym** repozytorium.

* Jeżeli robimy pulla z naszej **wspólnej** wersji to musimy dodać ją jako nowy remote: 
`git remote add common https://github.com/WarszawskaGrupaWspolnegoKodowania/Coding_Buddy.git`

* Następnie żeby zmerge’ować należy wykonać polecenia: 
`git pull common master`

I `git push`

* Praca domowa:
https://git-scm.com/book/pl/v1/Podstawy-Gita-Rejestrowanie-zmian-w-repozytorium 

https://git-scm.com/book/pl/v1/Ga%C5%82%C4%99zie-Gita-Czym-jest-ga%C5%82%C4%85%C5%BA

https://www.atlassian.com/git/tutorials/
