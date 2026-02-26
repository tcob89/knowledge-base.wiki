Jeżeli potrzebujemy w szybki sposób zweryfikować sumę kontrolną pobranego pliku instalacyjnego, np. ze strony producenta oprogramowania możemy skorzystać z polecenia Get-FileHash w PowerShell jak w przykładzie poniżej:

`Get-FileHash C:\Sciezka\do\pliku\install.exe -Algorithm SHA256 | Format-List`

Natomiast aby porównać dwie sumy kontrolne można skorzystać z polecenia poniżej:

`(Get-FileHash C:\Sciezka\do\pliku\install.exe -A SHA256).hash -eq “XXXXXXXXXXX“`

Przydatne linki:

* https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-7.1
