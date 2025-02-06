Every two minutes there are followng entries in eventlog.

_Durch die Berechtigungseinstellungen für "Anwendungsspezifisch" wird dem Benutzer "NT-AUTORITÄT\Lokaler Dienst" (SID: S-1-5-19) unter der Adresse "LocalHost (unter Verwendung von LRPC)" keine Berechtigung vom Typ "Lokal Aktivierung" für die COM-Serveranwendung mit der CLSID _
_{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx} und der APPID {xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx} im Anwendungscontainer "Nicht verfügbar" (SID: Nicht verfügbar) gewährt. Die Sicherheitsberechtigung kann mit dem Verwaltungstool für Komponentendienste geändert werden._

![image](https://github.com/user-attachments/assets/66bab865-cfcd-4408-84fd-8b975e1a7166)

See https://learn.microsoft.com/en-us/answers/questions/281617/the-application-specific-permission-settings-do-no.

## Useful snippets

### Take ownership with your own account
Kindly follow these steps to make TrustedInstaller the owner of Windows Apps again
Right mouse button click on the file and choose Properties.
Click Security tab.
Click Advanced button.
Click Owner tab.
Click Edit button.
Click Other User or Group and type in <youraccount> instead of NT SERVICE\TrustedInstaller.
Press Ok on all dialogs until all property dialogs are closed.


### DCOM Permission powershell utility
```
install-module -name DCOMPermissions
Grant-DCOMPermission -ApplicationID "{316CDED5-E4AE-4B15-9113-7055D84DCC97}" -Permissions LocalLaunch,LocalActivation -OverrideConfigurationPermissions

cmdlet Grant-DComPermission at command pipeline position 1
Supply values for the following parameters:
Type: Launch
Account: <yourname>
```
