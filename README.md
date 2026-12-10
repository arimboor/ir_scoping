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



The file system timeline shows two new ASP.NET compilations of default.aspx in C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\root. Each one produced a uniquely named assembly with a matching compilation record: App_Web_default.aspx.1e3ee34.kh86h59g.dll with default.aspx.1e3ee34.compiled, and App_Web_default.aspx.5bac1703.j9zn203h.dll with default.aspx.5bac1703.compiled. A new compilation of an unchanged page is consistent with the NemesIIS (CVE-2026-142748) exploit, which injects attacker code during ASP.NET runtime compilation. The two assemblies indicate at least two distinct exploit requests against this server. Unlike the other affected servers, the activity here was limited to probing, and no follow-on credential or secret harvesting was observed.

The timeline also records new IIS configuration history files, MetaBase_0000000048_0000000000.xml and MBSchema_0000000048_0000000000.xml, under C:\Windows\System32\inetsrv\History. IIS creates these snapshots when its configuration (applicationHost.config) changes. Comparing snapshot 48 with the previous snapshot will show whether the IIS configuration was modified during the attack window. The remaining entries in this view (Diagnosis and DiagTrack files, CTAC.json, GuestConfig and AppRepository files) are routine Windows and Azure activity and are not considered related to the compromise.
