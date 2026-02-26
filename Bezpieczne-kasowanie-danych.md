Aby bezpiecznie wyczyścić nośnik pamięci (w tym przypadku dysk HDD, SSD lub pamięć FLASH) ze znajdujących się na nim danych można wykorzystać jedną z kilku metod kasowania danych oficjalnie zalecanych przez międzynarodowe standardy takie jak np. DoD czy NISM:

* DoD 5220.22M
* DoD Short
* RCMP TSSIT OPS-II
* Gutmann Wipe
* NIST 800-88

W przypadku kasowania danych z dysków HDD nadal wykorzystywanym standardem jest np. DoD 5220.22M lub DoD Short. W przypadku dysków SSD i pamięci FLASH należy kasować dane z wykorzystaniem NIST 800-88 ze względu na inną budowę dysków.

Jednym z rekomendowanych narzędzi (darmowych) do kasowania danych jest aplikacja nwipe. Wchodzi ona m.in. w skład popularnego oprogramowania GParted w werji Live. Po uruchomieniu bootowalnej wersji GParted możemy z terminala linux wydać polecenie:

`sudo nwipe /dev/sdX`

gdzie X to litera dysku, którego chcemy użyć. Następnie za pomocą klawisza „m” przechodzimy do wyboru metody kasowania/nadpisywania danych, zatwierdzamy spacją. Aby rozpocząć proces zatwierdzamy nasz dysk spacją a następnie wciskając klawisz „S” uruchamiamy proces.

Przydatne linki:

* https://www.computerworld.pl/news/Skuteczne-czyszczenie-danych-przy-uzyciu-Linuksa,386643,3.html
* https://en.wikipedia.org/wiki/Nwipe#cite_note-FC164-6
* https://www.tomshardware.com/how-to/secure-erase-ssd-or-hard-drive
* https://www.makeuseof.com/tag/5-warning-signs-ssd-break-fail/
* https://www.pcworld.com/article/461014/how-to-securely-erase-your-hard-drive.html
* https://www.reddit.com/r/techsupport/comments/3o1dy8/dod_secure_erase_and_ssd/
* http://killdisk.com/notes.htm