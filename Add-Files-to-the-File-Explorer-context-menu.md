In order to add an option to launch Files to the File Explorer right-click context menu you need to install an `inf` file. It is simple to undo any changes made by uninstalling the `inf` file using Control Panel. This feature is completely optional and not necessary for the app to run.

To get started, create a blank file called `fileshere.inf`. Next copy and paste the code below into the file. Once you did that, save the file and then from Files Explorer, right-click on `fileshere.inf` and click install.

```
; "Files" Files

[FilesHereInstall]
CopyFiles = Files.Files.Inf
AddReg    = FilesHere.Reg

[DefaultInstall]
CopyFiles = Files.Files.Inf
AddReg    = FilesHere.Reg

[DefaultUnInstall]
DelFiles  = Files.Files.Inf
DelReg    = FilesHere.Reg

[SourceDisksNames]
55="Files Here","",1

[SourceDisksFiles]
FilesHere.INF=55

[DestinationDirs]
Files.Files.Inf = 17

[Files.Files.Inf]
FilesHere.INF

[FilesHere.Reg]
HKLM,%UDHERE%,DisplayName,,"%FilesHereName%"
HKLM,%UDHERE%,UninstallString,,"rundll32.exe syssetup.dll,SetupInfObjectInstallAction DefaultUninstall 132 %17%\FilesHere.INF"
HKCR,Directory\Shell\FilesHere,,,"%FilesHereAccel%"
HKCR,Directory\Shell\FilesHere,Icon,,"%FilesHereIcon%"
HKCR,Directory\Shell\FilesHere\command,,0x00020000, "%%LOCALAPPDATA%%\Microsoft\WindowsApps\files.exe -Directory" ""%1""
HKCR,Directory\Background\Shell\FilesHere,,,"%FilesHereAccel%"
HKCR,Directory\Background\Shell\FilesHere,Icon,,"%FilesHereIcon%"
HKCR,Directory\Background\Shell\FilesHere\command,,0x00020000, "%%LOCALAPPDATA%%\Microsoft\WindowsApps\files.exe -Directory" ""%V""
HKCR,Drive\Shell\FilesHere,,,"%FilesHereAccel%"
HKCR,Drive\Shell\FilesHere,Icon,,"%FilesHereIcon%"
HKCR,Drive\Shell\FilesHere\command,,0x00020000, "%%LOCALAPPDATA%%\Microsoft\WindowsApps\files.exe -Directory" ""%1\""

[Strings]
FilesHereName="Files"
FilesHereAccel="Open Files"
UDHERE="Software\Microsoft\Windows\CurrentVersion\Uninstall\FilesHere"
FilesHereIcon=""%%LOCALAPPDATA%%\Microsoft\WindowsApps\files.exe",0"
```