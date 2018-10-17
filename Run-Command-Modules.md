## Run Command
#### Overview<br>
Runs a command as new process;<br>
#### PowerShell<br>
`[WheresMyImplant.Run]::RunCMD("Command", "Args")`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Run,RunCMD "Command","Args"`<br>

## Run Powershell Command
#### Overview<br>
Runs a powershell command in a new runspace;<br>
#### PowerShell<br>
`[WheresMyImplant.Run]::RunPowerShell("CommandAndArgs")`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Run,RunPowerShell "CommandAndArgs"`<br>

## Run XP_CmdShell Command
#### Overview<br>
Runs a command via XP_CmdShell;<br>
#### PowerShell<br>
`[WheresMyImplant.Run]::RunXpCmdShell("Server", "Database", "Username", "Password", "Command")`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Run,RunPowerShell "Server","Database","Username","Password","Command"`<br>