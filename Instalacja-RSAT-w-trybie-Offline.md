Aby zainstalować dodatkową funkcjonalność RSAT (Remote Server Administration Tools) w trybie offline należy:

Pobrać obraz instalacyjny pakietu FOD (Features On Demand). Następnie zawartość obrazu rozpakować do wybranego folderu. Z pomocą konsoli PowerShell wydać polecenie:

`Get-WindowsCapability -Online -Name "*RSAT*" -Limitaccess -Source C:\ścieżka\do\rozpakowanego\obrazu\FOD`

Powyższe polecenie zwróci listę wszystkich dostępnych funkcjonalności możliwych do pobrania z rozpakowanego pakietu FOD. Następnie instalujemy interesującą nas funkcjonalność za pomocą polecenia, np. :

`Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0 -Limitaccess -Source C:\ścieżka\do\rozpakowanego\obrazu\FOD`

Przydatne linki:

* https://windowstechno.com/installing-rsat-tools-online-or-offline/