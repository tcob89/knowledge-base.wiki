Aby wyczyścić zawartość dysku z wykorzystaniem wbudowanego w system Windows narzędzia DiskPart należy:

1. Uruchomić konsole `cmd.exe`
2. Wpisać polecenie `diskpart`
3. Wyświetlić listę dostępnych nośników `list disk`
4. Wskazać określony dysk `select disk X` gdzie `X` to numer dysku
5. Wydać polecenie szybkiego czyszczenia danych "clean" lub dokładnego (zerowania) "clean all"