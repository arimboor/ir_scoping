1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


| mv-expand Type = bag_keys(NewThings) to typeof(string)
| mv-expand Value = NewThings[Type] to typeof(string)
| project userPrincipalName, Type, Value, FirstNew



In Hyper-V Manager, "Edit Disk" in the Actions pane has a Convert option that turns the .vhd into a .vhdx. Then the New Virtual Machine wizard builds the Gen 2 VM, and in the VM's Settings, under Security, he can pick the Secure Boot template.


<YourMftTable>
| where SI_CreatedOn between (datetime(2026-12-09 10:46) .. datetime(2026-12-10 17:00))
| where PathName has_any (
    @"\inetpub\",
    @"\Temporary ASP.NET Files\",
    @"\Windows\Temp\",
    @"\ProgramData\",
    @"\Users\DefaultAppPool\",
    @"\Users\Public\",
    @"\System32\inetsrv\",
    @"\System32\Tasks\")
| where Extension !in~ (".log", ".etl", ".tmp", ".pf")
| project SI_CreatedOn, FileName, PathName, Extension
| order by SI_CreatedOn asc


