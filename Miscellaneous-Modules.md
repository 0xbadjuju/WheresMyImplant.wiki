## Read File Bytes
#### Overview<br>
Read in a file and outputs the file as a byte array string or a base64 encoded string.<Br>
#### PowerShell<br>
`[WheresMyImplant.Misc]::GetFileBytes("FileName", "Base64Output")`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Mics,GetFileBytes "FileName","Base64Output"`<br>

## Generate NTLM
#### Overview<br>
Generates a NTLM Hash based off an input string.<Br>
#### PowerShell<br>
`[WheresMyImplant.Misc]::GenerateNTLMString("Input")`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Mics,GenerateNTLMString "Input"`<br>

__All other functions are internal__