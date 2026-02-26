Aby móc zdalnie usunąć profil użytkownika z określonej stacji roboczej należy z poziomu konsoli PowerShell wykonać następujące polecenie:

`Get-CimInstance -ComputerName NazwaStacji -Class Win32_UserProfile | Where-Object { $_.LocalPath.split('\')[-1] -eq 'NazwaUżytkownika' } | Remove-CimInstance`

Jednak, aby polecenie mogło się wykonać poprawnie należy wcześniej uruchomić na stacji docelowej usługę Windows Management Instrumentation (skrót. WMI). W tym celu potrzebne jest uruchomić przystawkę Zarządzanie komputerem, rozwinąć zakładkę Usługi i aplikacje, następnie poprzez kliknięcie prawym przyciskiem myszy na Sterowanie usługą WMI i wybrać Właściwości. W zakładce Zabezpieczenia wybrać przycisk Zabezpieczenia a następnie przyznać uprawnienia wybranym użytkownikom na korzystanie z usługi WMI. Aby sprawdzić czy konfiguracja przebiegła pomyślnie można zdalnie wykonać polecenie:

`Get-WmiObject Win32_OperatingSystem -ComputerName NazwaStacji`

W przypadku chęci wykonania np. polecenia Get-CimInstance wykorzystującego WinRM należy na maszynie docelowej należy uruchomić w konsoli systemu Windows kreator wydając komendę winrm quickconfig.

Przydatne linki:

* https://www.site24x7.com/help/admin/adding-a-monitor/configuring-wmi.html
* https://learn.microsoft.com/en-us/windows/win32/wmisdk/starting-and-stopping-the-wmi-service
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/how-to-enable-windows-remote-shell
* https://learn.microsoft.com/en-us/windows/win32/wmisdk/securing-a-remote-wmi-connection
* https://learn.microsoft.com/en-us/windows/win32/wmisdk/connecting-to-wmi-remotely-starting-with-vista
* https://adamtheautomator.com/powershell-delete-user-profile/
* https://www.nextofwindows.com/delete-user-profiles-on-a-remote-computer-in-powershell
* https://www.techtarget.com/searchwindowsserver/definition/Windows-Management-Instrumentation
* https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/remove-wmiobject?view=powershell-5.1