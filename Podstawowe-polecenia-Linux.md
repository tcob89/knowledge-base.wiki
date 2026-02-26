Poniżej lista najbardziej podstawowych poleceń wykorzystywanych na co dzień podczas pracy z systemem Linux:

1. Logowanie
* passwd – zmiana hasła aktualnego użytkownika
* su tomek – zalogowanie się na konto użytkownika „tomek”
* w – pokazuje informacje nt. aktualnie zalogowanych użytkowników w systemie
* finger tomek – pokazuje informacje nt. użytkownika „tomek”
* logout – wylogowanie użytkownika z terminala
* exit – wyjście użytkownika z terminala/powłoki

2. Poruszanie się po katalogach
* cd – przejście do katalogu domowego
* cd pliki – przejście do katalogu „pliki”
* cd /home/user/pliki – przejście bezwzględne to katalogu „pliki”
* cd ../. – przejście do katalogu znajdującego się niżej
* pwd – wyświetla ścieżkę do aktualnego katalogu w którym znajduje się użytkownik

3. Operacje na plikach i katalogach
* mkdir pliki – utworzenie katalogu „pliki”
* rmdir pliki – usunięcie katalogu „pliki” (jeżeli jest pusty)
* rm -r pliki – usunięcie katalogu „pliki” (jeżeli nie jest pusty)
* touch plik – utworzenie pliku o nazwie „plik”
* rm plik – usunięcie pliku o nazwie „plik”
* cp plik kopia_pliku – kopiuje plik o nazwie „plik” do pliku o nazwie „kopia_pliku”
* mv plik katalog/ – przeniesie plik o nazwie „plik” do katalogu o nazwie „katalog”
* mv plik plik_nowy – zmieni nazwę pliku „plik” na „plik_nowy”
* gzip -d archiwum.gz – rozpakowanie zawartości pliku archiwum.gz

4. Wyszukiwanie plików i katalogów
* ls – wyświetla aktualną listę plików i katalogów w aktualnie znajdującej się ścieżce
* ls -la – j.w wraz z informacjami o nadanych prawach dostępu, jego właścicielach i grupach do których należą
* locate plik – wyszukuje w systemie pliki i foldery o nazwie „plik” lub zawierające w nazwie fragment „plik”
* less plik – szybkie przeglądanie zawartości pliku „plik”

5. Zarządzanie oprogramowaniem (Debian)
* apt-get install przeglądarka – instaluje w systemie program o nazwie „przeglądarka”
* apt-get remove przeglądarka – kasuje z systemu program o nazwie „przeglądarka” (pozostawiając pliki tylko konfiguracyjne)
* apt-get purge przeglądarka – j.w wraz ze wszystkimi plikami konfiguracyjnymi programu „przeglądarka”
* apt-get autoremove – kasuje z systemu niewykorzystywane biblioteki i paczki zależne, które nie są już wykorzystywane (np. po odinstalowaniu w/w programu „przeglądarka”)

6. Zarządzanie prawami dostępu

Prawa dostępu: r – read (odczyt), w – write (zapis), x – execute (wykonanie)

Grupy użytkowników: u – user (właściciel), g – group (grupa), o – other (inni)

* chmod +r plik – nadanie prawa do odczytu pliku
* chmod +w plik – nadanie prawa do modyfikacji pliku
* chmod +x plik – nadanie prawa do wykonania pliku
* chmod +rx plik – nadanie prawa do odczytu i wykonania pliku
* chmod u+r plik – nadanie prawa właścicielowi pliku do jego odczytu
* chmod g+w plik – nadanie prawa grupie do modyfikacji pliku
* chmod x+o plik – nadanie prawa wykonania pliku wszystkim pozostałym użytkownikom
* chmod -R +x folder – nadanie danemu folderowi i całej jego zawartości prawo wykonywania

7. Zarządzanie procesami
* ps – wyświetla listę procesów uruchomionych przez użytkownika
* ps a – wyświetla listę procesów wszystkich użytkowników
* top – dynamiczna lista procesów
* kill 1010 – zamyka proces o PID = 1010
* kill -9 1234 – zabija bezwarunkowo proces o PID = 1234
* killall opera – zamyka wszystkie procesy mające w nazwie „opera”

8. Zarządzanie dyskami
* df -h – wyświetla listę dysków, partycji i ich pojemności
* df -h /dev/sda1 – j.w. dla ścieżki /dev/sda1
* du -sh katalog – podaje zajętość miejsca danego katalogu
* du -h katalog – podaje zajętość miejsca poszczególnych podkatalogów
* mount -t ext4 /dev/sdb1 /home – montuje partycje „sdb1” z dysku „sdb” do katalogu „home”
* umount /dev/sdb1 – wymontowuje partycję „sdb1” z katalogu „home”