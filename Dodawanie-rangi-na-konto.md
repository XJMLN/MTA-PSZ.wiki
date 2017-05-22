Aby dać komuś rangę moderator lub wyższą w pierwszej kolejności konto musi posiadać ustawiony odpowiedni poziom ('level'). Wchodzimy więc do bazy danych, tabela psz_users i edytujemy poziom dla danego konta.

Następnie osoba musi stworzyć konto, komendą: 

`/register <login> <hasło>`

Po dodaniu konta, osoba ta może się na nie zalogować - lecz nie będzie miała rangi.

Logujemy się komendą:


`/login <login> <hasło>`

Aby nadać rangę dla konta, musimy wejść do pliku ACL i dodać nową linijkę.

Poziomy zapisane w bazie danych, w tabeli z kontami to:
1 - moderator
2 - administrator
3 - administrator ROOT
4 - konsola