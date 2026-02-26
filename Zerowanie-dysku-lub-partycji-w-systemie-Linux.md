Jeżeli chcemy całkowicie wyczyścić dysk (zastąpić go np. samymi zerami) wykonujemy poniższe polecenie:

`dd if=/dev/zero of=/dev/XXX bs=1M`

Dla większego bezpieczeństwa możemy także wyczyścić dysk zastępując jego dane losowymi wartościami:

`dd if=/dev/urandom of=/dev/XXX bs=1M`

Zerowanie samego sektoru MBR wykonujemy poprzez:

`dd if=/dev/zero of=/dev/XXX bs=446 count=1`

W miejsce „XXX” wstawiamy oczywiście nazwę naszego dysku lub partycji, np. sda, sdb czy hda lub partycji sda2 czy hdb1.

Przydatne linki:

* https://how-to.fandom.com/wiki/How_to_wipe_a_hard_drive_clean_in_Linux