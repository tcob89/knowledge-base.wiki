Aby móc za pomocą PowerShella np. wyłączyć szyfrowanie TLS 1.0 w rejestrze systemu tworzymy nowy wpis w rejestrze poprzez:

`New-Item -Path "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Server" -Force`

`New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Server" -Name Enabled -PropertyType DWORD -Value 0`

Jeżeli chcemy cofnąć zmianę wystarczy, że wykonamy polecenie:

`Remove-Item -Path "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0" -Recurse`