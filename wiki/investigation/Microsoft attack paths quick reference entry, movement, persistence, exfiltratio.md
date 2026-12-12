# Microsoft attack paths quick reference: entry, movement, persistence, exfiltration

Dec 12, 2026 · @joe

## How to use

A short reference to the paths most often seen in Microsoft on-prem, cloud and hybrid intrusions over the last few years. Not a full MITRE mapping and not a playbook. Each bullet names the technique and, in brackets, the detailed doc to open next.

## Initial access

### On-prem

- Exploited internet-facing Microsoft servers: Exchange, SharePoint, IIS-hosted apps \[Exchange, SharePoint, IIS docs\]
- Exposed RDP and RD Gateway with weak or reused passwords \[on-prem AD, event reference\]
- VPN and remote access with stolen credentials and no MFA \[on-prem AD\]
- Phishing payloads on endpoints: LNK, ISO, OneNote, macros, HTML smuggling \[Windows 11 set\]
- Fake installers from malvertising or SEO poisoning \[Windows 11 set\]
- Abused remote management tools already installed or newly installed \[Windows 11 set\]

### Cloud

- Password spray and credential stuffing, especially against legacy auth or accounts without MFA \[Entra investigation, Entra sign-in reference\]
- Adversary-in-the-middle phishing that steals session tokens \[Entra investigation\]
- Device code phishing \[Entra sign-in reference: `AuthenticationProtocol` deviceCode\]
- OAuth consent phishing \[Entra audit docs\]
- MFA fatigue and help desk social engineering for MFA or password resets \[Entra audit docs\]
- Tokens and cookies stolen by infostealers on personal or unmanaged devices \[Entra investigation\]
- Leaked service principal secrets or certificates from code, config or pipelines \[Entra investigation, IIS doc\]
- Exposed storage keys, SAS URLs or publish profiles \[ARM investigation, Azure Storage doc\]; stolen AI service keys, LLMjacking and AI Search index draining \[Azure AI doc\]
- Guest, B2B and partner (GDAP) access abused \[Entra sign-in reference: cross-tenant fields\]

### Hybrid

- On-prem compromise reaching synced identities \[hybrid AD and Entra\]
- Cloud admin reaching on-prem through Arc, Intune or password writeback \[hybrid AD and Entra, Arc doc\]

## Lateral movement

### On-prem

- Pass-the-hash and pass-the-ticket \[on-prem AD, event reference\]
- RDP, SMB with PsExec-style services, WMI, DCOM and PowerShell remoting \[on-prem AD, Windows 11 artifact reference\]
- Kerberoasting to service accounts, then their access \[on-prem AD\]
- DCSync, then any account \[on-prem AD\]
- GPO abuse to push code to many machines \[on-prem AD\]
- ADCS certificates to impersonate users \[ADCS doc\]
- SQL linked servers and service accounts \[SQL Server doc\]
- Child domain to forest root, and across trusts \[multi-domain doc\]

### Cloud

- Reusing a token across resources it's valid for \[Entra investigation, token-to-log mapping\]
- Adding credentials to apps or service principals, then signing in as them \[Entra audit docs\]
- Role escalation: PIM activation, Owner or User Access Administrator, RBAC admin \[ARM investigation, Entra investigation\]
- Run Command or extensions on VMs, then using their managed identity \[ARM investigation, Compute and VM pages\]
- listKeys, publish profiles and Key Vault secrets opening other services \[ARM investigation\]
- AKS: from a pod to the node, the cluster identity or Azure \[AKS doc\]
- Multi-tenant apps and cross-tenant access into other tenants \[Entra investigation\]

### Hybrid

- On-prem to cloud: Entra Connect server, AD FS signing certificate (Golden SAML), Seamless SSO key, PTA agent, synced admins, stolen PRTs \[hybrid AD and Entra\]
- Cloud to on-prem: Arc Run Command and extensions, Intune scripts, password writeback, Azure VMs with VPN or ExpressRoute into the network \[Arc doc, hybrid AD and Entra\]

## Persistence

### On-prem

- New accounts, privileged group membership, AdminSDHolder and ACL changes \[on-prem AD\]
- Scheduled tasks, services, Run keys and WMI subscriptions \[event reference, Windows 11 set\]
- Web shells and malicious IIS modules \[IIS, SharePoint, Exchange docs\]
- Golden and silver tickets, SID history, delegation, DSRM \[on-prem AD, multi-domain doc\]
- Certificates from ADCS, valid for years \[ADCS doc\]
- SQL logins, Agent jobs, CLR assemblies \[SQL Server doc\]
- Stolen machine keys on SharePoint and IIS \[SharePoint, IIS docs\]

### Cloud

- New secrets, certificates or federated credentials on apps \[Entra audit docs\]
- Consent grants and app role assignments \[Entra audit docs\]
- MFA methods and devices registered for victims \[Entra audit docs\]
- Federation and domain backdoors; cross-tenant trust changes \[Entra audit docs, hybrid AD and Entra\]
- Conditional access exclusions and trusted named locations \[Entra audit docs\]
- Automation runbooks, webhooks, Logic Apps, template deployments, user-assigned identities \[ARM investigation\]
- Stolen keys, publish profiles and SAS that outlive identity resets \[ARM investigation\]
- Attacker machines onboarded to Arc, or AKS workloads and service accounts added \[Arc, AKS docs\]

### Hybrid

- Rogue PTA agent, AD FS signing certificate, Seamless SSO key, sync rule changes, soft or hard match takeover \[hybrid AD and Entra\]

## Data exfiltration

### On-prem

- Sync and transfer tools: rclone, MEGAsync, WinSCP, cloud storage clients \[on-prem AD ransomware section, Windows 11 set\]
- Archives staged on file servers, then pulled over SMB or web shells \[on-prem AD, IIS doc\]
- Mailbox exports to PST \[Exchange doc\]
- SQL backups to shares, bcp or sqlcmd exports \[SQL Server doc\]
- SharePoint content downloads or content database copies \[SharePoint doc\]

### Cloud

- OAuth apps reading mail and files through Graph \[Entra investigation, UAL and Graph docs\]
- Mass SharePoint and OneDrive downloads; anonymous or external sharing links \[UAL docs\]
- Mailbox forwarding and inbox rules \[UAL docs, Entra audit docs\]
- Storage data pulled with keys, SAS or AzCopy \[ARM investigation, storage docs\]
- Key Vault secrets read \[Key Vault doc\]
- Database exports and disk snapshots exported through a SAS URL (`beginGetAccess`) \[ARM investigation\]
- eDiscovery or content search used to collect data \[UAL docs\]

### Hybrid

- On-prem files moved into OneDrive or SharePoint, then shared out \[UAL docs, Windows 11 set\]
- Cloud data pulled to on-prem hosts the attacker controls, through VPN or Arc \[Arc doc\]
