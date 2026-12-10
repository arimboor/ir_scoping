1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).



DeviceProcessEvents
| where Timestamp between (datetime(2026-12-09) .. datetime(2026-12-11))
| where InitiatingProcessFileName in~ ("w3wp.exe", "cmd.exe")
| where ProcessCommandLine has_any ("machineKey", "AutoGenKeyV4", "APP_POOL_CONFIG", "list apppool", "Winlogon", "HKCU\\Environment", "cmdkey", "findstr", "/c set")
| project Timestamp, DeviceName, FileName, ProcessCommandLine, AccountName
| order by Timestamp asc



DeviceProcessEvents
| where Timestamp between (datetime(2026-12-09) .. datetime(2026-12-11))
| where InitiatingProcessFileName in~ ("w3wp.exe", "cmd.exe")
| where ProcessCommandLine has_any ("whoami", "hostname", "dir ", "schtasks", "Services\\W3SVC", "echo RCE")
| project Timestamp, DeviceName, FileName, ProcessCommandLine, AccountName
| order by Timestamp asc



After reconnaissance, the threat actor moved on to harvesting credentials and secrets. The findstr searches (highlighted in red) went through the IIS configuration folder (inetsrv\config), the .NET Framework configuration including machine.config, web.config, the web root and ProgramData for keywords such as passwords, connection strings, machine keys, encryption and decryption keys, API keys, tokens, AWS access keys and database URLs. Because these searches used the /m switch, they returned only the names of files containing a match, which would show the threat actor where secrets were stored.

The commands highlighted in orange returned secrets directly. appcmd list config /section:system.web/machineKey dumped the ASP.NET machine key configuration, appcmd list apppool /text:* listed every application pool with its full settings, including identities, and type %APP_POOL_CONFIG% printed the application pool's complete configuration. These were supported by queries of the auto-generated machine key (AutoGenKeyV4), Winlogon auto-logon settings, environment variables and stored credential targets (cmdkey /list). As the output of each command was returned in the HTTP response, the machine key and any credentials in these locations should be treated as compromised and rotated.
