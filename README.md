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
