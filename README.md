1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


<YourEventLogTable>
| where TimeCreated between (datetime(2026-12-09 10:46) .. datetime(2026-12-10 17:00))
| where (Channel == "Application" and Provider has "ASP.NET" and EventId in (1309, 1316))
     or (Channel == "System" and EventId == 7045)
     or (Channel == "Security" and EventId in (4688, 4720, 4624, 4732))
     or (Channel == "Microsoft-Windows-TaskScheduler/Operational" and EventId == 106)
     or (Channel == "Microsoft-Windows-PowerShell/Operational" and EventId == 4104)
     or (Channel == "Microsoft-Windows-Windows Defender/Operational" and EventId in (1116, 1117))
| project TimeCreated, Channel, Provider, EventId, Message
| order by TimeCreated asc

