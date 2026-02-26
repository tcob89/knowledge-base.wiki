Aby szybko udostępnić zawartość wybranego katalogu np. poprzez przeglądarkę można wykorzystać prosty serwer HTTP za pomocą pythona.

Na początku przechodzimy do wybranego katalogu, np. /home/users/użytkownik a następnie z konsoli wydajemy polecenie:

`python -m SimpleHTTPServer 8000`

W tym momencie wpisując w przeglądarce adres „http://adres_ip_maszyny:8000” będziemy mogli w szybki i prosty sposób pobrać interesujące nas pliki z wskazanego katalogu.