Aby szybko wyszukać kontener, w którym znajduje się dana stacja robocza w drzewie Active Directory możemy wykorzystać poniższe polecenie w PowerShell:

`Get-ADComputer -Identity NazwaStacji`

Jako informację zwrotną otrzymamy komunikat w którym zostanie wyświetlona m.in. ścieżka docelowego kontenera w którym znajduje się stacja robocza, tj.:

`DistinguishedName: CN=NazwaStacji,OU=Kontener1,OU=Kontener2,OU=Kontener3,DC=Nazwadomeny,DC=XY`Z

Jest to znacznie szybszy i przyjemniejszy sposób niż wyszukiwanie stacji w strukturze katalogów Active Directory za pomocą przystawki.

Przydatne linki:

* https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adcomputer?view=windowsserver2022-ps
* https://woshub.com/get-adcomputer-getting-active-directory-computers-info-via-powershell/