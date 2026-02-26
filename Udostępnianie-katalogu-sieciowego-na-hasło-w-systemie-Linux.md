Aby udostępnić (na hasło) katalog w sieci lokalnej przy użyciu protokołu SAMBA z maszyny z systemem Linux należy:

Utworzyć nowe konto użytkownika w systemie:

`useradd użytkownik`

Nadać hasło dla wyżej wymienionego użytkownika:

`passwd użytkownik`

Przejść do konfiguracji pliku smb.conf:

`nano /etc/samba/smb.conf`

Dodać informacje o udostępnionych zasobie jak poniżej:

`[nazwa_katalogu]`

`path = /sciezka/do/katalogu`

`valid users = użytkownik`

`read only = no`

`guest ok = no`

`browsable = yes`

`public = no`

`writable = yes`

`directory mode = 0777`

Dodać wyżej w/w użytkownika do usługi SAMBA:

`smbpasswd -a użytkownik`

Zrestartować lub przeładować usługę:

`service samba restart lub /etc/init.d/samba restart`

Przejść do udostępnionego katalogu z innego urządzenia

Podczas pojawienia się okna logowania wpisać nazwę użytkownika oraz hasło nadane w pkt. 1 oraz 2.

Komentarz: w przypadku, gdy nie jest możliwy dostęp do folderu lub wpisywane hasło nie jest poprawne warto spróbować usunąć wszystkie zapamiętane poświadczenia logowania do dysków sieciowych poprzez wydanie polecenia (dla systemów Windows)

`net use * /delete`