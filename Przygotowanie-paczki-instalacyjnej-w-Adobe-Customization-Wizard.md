1. Pobieramy plik instalacyjny Adobe Reader (np. DC) z rozszerzeniem .exe z serwera FTP: ftp://ftp.adobe.com/pub/adobe/reader/win/AcrobatDC/1500720033/AcroRdrDC1500720033_pl_PL.exe

2. Pobieramy plik instalacyjny Adobe Customization Wizard w wersji odpowiedniej dla Adobe Reader (w naszym wypadku wersji DC) z tej strony: https://www.adobe.com/devnet-docs/acrobatetk/tools/Wizard/index.html

3. Rozpakowujemy pobrany plik instalacyjny **AcroRdrDC1500720033_pl_PL.exe**

4. Instalujemy i uruchamiamy **Adobe Customization Wizard**

5. Z menu wybieramy **"File > Open"** package a następnie wczytujemy z wcześniej rozpakowanego folderu plik **AcroRead.msi**
Teraz dokonujemy istotnych dla nas modyfikacji w instalatorze Adobe Readera w panelu Adobe Customization Wizard:
Uwaga: aby było łatwiej dokonywać niektórych modyfikacji w instalatorze przy pomocy przeciągania kluczy rejestru należy wcześniej zainstalować na komputerze Adobe Readera lub już zainstalowanego skonfigurować wedle naszych wymagań. W ten sposób funkcje, które chcemy ująć w nowym instalatorze domyślnie a nie są dostępne z pól czy checkboxów Adobe Customization Wizard można włączyć właśnie poprzez wykorzystanie i „przeciąganie” obecnych wartości klucza rejestru.

Po dokonaniu wszystkich modyfikacji zapisujemy paczkę poprzez **"File > Save Package"** a następnie wybieramy Transform > Generate Transform i nadpisujemy plik **AcroRead.mst**

Przygotowaną przez nas paczę instalacyjną uruchamiamy za pomocą pliku **setup.exe**

Przydatne linki:

* https://www.adobe.com/devnet-docs/acrobatetk/tools/AppSec/protectedmode.html
* https://www.adobe.com/devnet-docs/acrobatetk/tools/AdminGuide/basicconfig.html#accepting-the-eula
* https://www.adobe.com/devnet-docs/acrobatetk/tools/AdminGuide/properties.html
* https://www.adobe.com/devnet-docs/etk_deprecated/tools/Wizard11/overview.html#product-downloads
* https://www.adobe.com/devnet-docs/acrobatetk/tools/Wizard/index.html
* https://www.adobe.com/devnet-docs/acrobatetk/tools/Wizard/deployment.html
* https://www.adobe.com/devnet-docs/acrobatetk/tools/Wizard/basics.html
* https://www.sccm.ie/how-to/60-install-adobe-reader-dc-with-sccm

