Aby zainstalować .NET Framwerok 3.5 bez dostępu do internetu w pierwszej kolejności należy zamontować obraz płyty instalacyjnej Windows 10 w systemie lub wykorzystać nośnik instalacyjny.

Następnie otwieramy wiersz poleceń z uprawnieniami administratora a następnie wydajemy polecenie:

`DISM /Online /Enable-Feature /FeatureName:NetFx3 /All /LimitAccess /Source:d:\sources\sxs`
gdzie d:\sources\sxs to ścieżka naszego obrazu instalacyjnego.

Przydatne linki:

* [https://docs.microsoft.com/pl-pl/windows-hardware/manufacture/desktop/deploy-net-framework-35-by-using-deployment-image-servicing-and-management–dism](https://docs.microsoft.com/pl-pl/windows-hardware/manufacture/desktop/deploy-net-framework-35-by-using-deployment-image-servicing-and-management--dism)
* https://winaero.com/offline-install-of-net-framework-3-5-in-windows-10-using-dism/