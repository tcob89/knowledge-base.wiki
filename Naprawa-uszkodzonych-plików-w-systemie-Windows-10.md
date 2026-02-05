W przypadku problemów z poprawnym działaniem systemu Windows, np. brakiem możliwości wykonania aktualizacji systemu lub innymi nieoczekiwanymi zachowaniami warto wyszukać i naprawić uszkodzone elementy systemu.

W tym celu w pierwszej kolejności można wykonać przy użyciu wiersza polecenia (z uprawnieniami administratora) polecenie:

1. `DISM /Online /Cleanup-Image /CheckHealth` – w celu szybkiego sprawdzenia czy nasze obrazy lub pliki naprawcze systemu zostały uszkodzone
2. `DISM /Online /Cleanup-Image /ScanHealth` – jak wyżej z tym, że sprawdzenie trwa dłużej i dokładniej
3. `DISM /Online /Cleanup-Image /RestoreHealth` – w przypadku gdy system znajdzie uszkodzone pliki należy wykonać powyższe polecenie w celu ich naprawy za pomocą Windows Update
4. `Dism /Online /Cleanup-Image /RestoreHealth /Source:wim:E:\Sources\install.wim:1 /limitaccess` – jeżeli uszkodzeniu uległa usługa Windows Update warto odtworzyć uszkodzone pliki przy pomocy obrazu instalacyjnego systemu Windows. W tym celu należy użyć oryginalnego nośnika lub utworzyć nośnik instalacyjny przy użyciu narzędzia „[Media Creation Tool](https://www.microsoft.com/pl-pl/software-download/windows10)” i wskazać znajdujący się w nim plik install.wim znajdujący się w ścieżce `LiteraDysku:\sources\`. W przypadku, gdy w podanej lokalizacji znajduje się plik z rozszerzeniem .esd zamiast .wim należy dokonać konwersji, która została opisana krok po kroku [pod tym adresem](https://www.youtube.com/watch?v=u44hggPLu7w).
5. Na sam koniec należy wykonać polecenie `sfc /scannow` w celu naprawy pozostałych plików.

Przydatne linki:

* https://www.download.net.pl/jak-naprawic-uszkodzone-pliki-w-windows-10-za-pomoca-komendy-dism/n/8273/
* https://www.youtube.com/watch?v=u44hggPLu7w