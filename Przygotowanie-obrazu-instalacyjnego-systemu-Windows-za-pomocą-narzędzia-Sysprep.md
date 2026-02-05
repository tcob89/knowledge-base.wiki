Instalujemy czystą wersję systemu Windows 10. Na etapie pojawienia się tzw. ekranu „`Out-of-Box Experience`” czyli kreatora konfiguracji systemu wciskamy klawisze `Ctrl+Shift+F3`.

1. System uruchomi się ponownie i zostaniemy automatycznie zalogowani na konto Administratora w tzw. trybie serwisowym/audytu.

2. Na środku ekranu pojawi nam się okno narzędzia Sysprep, którego nie zamykajmy (przyda się później).

3. W tym trybie możemy instalować dodatkowe oprogramowanie, aktualizacje Windows Update oraz dokonać konfiguracji systemu wedle naszych potrzeb.

4. Po zakończonych pracach dot. dostosowania systemu zmieniamy ustawienia w oknie aplikacji Sysprep na poniższe:
> * System Cleanup Action: Enter System Out-of-Box Experience (OOBE)
> * Generalize: Yes
>* Shutdown Options: Shutdown

5. Zatwierdzamy klikając „OK” i zamykamy system. Od tej chwili możemy przystąpić do wykonania obrazu systemu lub klonowania na inny komputer.

Przydatne linki:

* https://theitbros.com/sysprep-windows-machine/
* https://www.tenforums.com/tutorials/3020-customize-windows-10-image-audit-mode-sysprep.html
* https://www.youtube.com/watch?v=n7cIVKMPZZU
* https://social.technet.microsoft.com/Forums/lync/en-US/ddbf9b65-ad42-4ac1-96be-89f2af53551b/updating-windows-10-in-audit-mode?forum=win10itprosetup