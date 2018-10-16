## Add Local User
#### Overview<br>
Creates a local unprivileged user.<Br>
#### PowerShell<br>
`[WheresMyImplant.Persistence]::AddLocalUser("Username", "Password", "IsAdmin")`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Persistence,AddLocalUser "Username","Password","IsAdmin"`<br>

## Install WMI Provider
#### Overview<br>
Registers the Implant as WMI Provider<Br>
#### PowerShell<br>
`[WheresMyImplant.Persistence]::Install()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Persistence,Install`<br>
#### InstallUtil<br>
`InstallUtil.exe /install WheresMyImplant.dll`