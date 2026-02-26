Aby przeskanować dysk pod względem uszkodzonych sektorów można wykorzystać program badblocks:

`badblocks -v /dev/XXX > badsectors.txt`

Jeżeli zostaną znalezione uszkodzone sektory zostaną one zapisane do pliku badsectors.txt.

Następnie należy wskazać systemowi, aby w/w sektory pomijał podczas operacji poprzez:

`e2fsck -l badsectors.txt /dev/XXX (dla systemu plików ext2/ext3/ext4)`

lub

`fsck -l badsectors.txt /dev/XXX` (dla pozostałych)

Ogólny stan dysków można także sprawdzić przy pomocy narzędzia smartmontools:

`smartctl -H /dev/XXX`

lub

użyć dodatkowych parametrów „-a” oraz „-x” dla wyświetlenia szczegółowych informacji.

Przydatne linki:

* https://www.tecmint.com/check-linux-hard-disk-bad-sectors-bad-blocks/
