# Scoping questionnaire: on-prem (AD, servers, endpoints)

Dec 12, 2026 · @joe

## How to use

Ask the first-call questions on every incident, then the sections that match what's in scope. If AD is synced to Entra or servers are connected through Arc, also use the hybrid questionnaire.

## First-call questions (every incident)

### What happened

- [ ] What did you see, and when: an alert, encrypted files, a ransom note, odd logons, a user report?
- [ ] What is the earliest suspicious activity you know of, and the latest? Is it still happening?
- [ ] Which machines, servers and accounts do you believe are affected?
- [ ] Any attacker IPs, file names, hashes, tools or ransom note names you've seen?
- [ ] Is anything business-critical down right now?

### What's been done

- [ ] What have you changed already: machines shut down, rebuilt, wiped, isolated; passwords reset; accounts disabled?
- [ ] Has anyone collected memory, disk images or logs? Where are they?
- [ ] Have any machines been powered off? (Memory is lost; note which ones.)
- [ ] Is anyone else involved: another IR firm, insurer, law enforcement?

### Business context

- [ ] What matters most: restoring service, stopping spread, knowing what data was taken, or a reporting deadline?
- [ ] Is regulated or personal data involved?
- [ ] Who are the decision makers and technical contacts, out of hours too?
- [ ] Is it safe to use email and Teams, or should we use another channel?

## Environment

- [ ] How many forests and domains? Any trusts to other forests or partners?
- [ ] How many domain controllers, and where? Any read-only DCs?
- [ ] Roughly how many servers and workstations, and which Windows versions?
- [ ] Is there AD Certificate Services? Exchange, SharePoint, SQL Server, IIS web apps exposed to the internet?
- [ ] How do people connect remotely: VPN, RD Gateway, Citrix, direct RDP, remote management tools?
- [ ] Is admin access tiered? Do admins use separate accounts and dedicated admin workstations? Is LAPS in place?
- [ ] Which EDR is deployed (Defender for Endpoint or other), and on how many machines? Defender for Identity on DCs?
- [ ] Where are backups, what product, and are any copies offline or immutable?

## Log availability

| Log | Ask | Why it matters |
| --- | --- | --- |
| DC Security logs | How big are they and how far back do they go? Forwarded anywhere? | Kerberos, NTLM, account and group changes; roll fast |
| Advanced audit policy | Is directory service access and change auditing on? Process creation with command lines? | Needed for DCSync, ACL and GPO evidence |
| PowerShell logging | Script block and module logging on? | Shows what scripts ran |
| Sysmon | Deployed? Which config? | Process, network, LSASS access |
| Server logs | IIS logs, SQL ERRORLOG and audit, Exchange admin audit, SharePoint ULS: kept how long? | Server-specific evidence |
| EDR | How long is telemetry kept? Can you export device timelines? | Fills gaps when Windows logs rolled |
| Firewall, VPN, proxy | Kept how long? Can you export for the window? | Entry point and exfiltration |
| SIEM | Which sources are collected, and retention? | Central history |

- [ ] Have any logs been cleared, or audit settings changed recently?
- [ ] Can you export DC Security logs now from every DC in every domain?

## Active Directory

- [ ] Which accounts are suspected compromised? Are any domain admins, enterprise admins or service accounts?
- [ ] Any new accounts, unexpected group membership changes, or GPO changes you've noticed?
- [ ] Have you seen alerts for DCSync, Kerberoasting, pass-the-hash or golden tickets (Defender for Identity or other)?
- [ ] When was krbtgt last reset?
- [ ] Are service accounts using group managed service accounts, or static passwords? Which have SPNs?
- [ ] For multiple domains or forests: which trusts exist, which direction, and is SID filtering or selective authentication on?
- [ ] For ADCS: which CAs and templates exist? Is web enrollment on? Has anyone reviewed template permissions?

## Servers

- [ ] **IIS:** which sites and apps, which are internet-facing, and what's in their config files (connection strings, keys, cloud secrets)? Patched for recent IIS and .NET issues?
- [ ] **SharePoint:** which version, how many farm servers, which farm and service accounts? Patched? Has anyone rotated machine keys?
- [ ] **Exchange:** which version and cumulative update? Hybrid with Exchange Online? Is mailbox auditing on?
- [ ] **SQL Server:** which instances and databases hold sensitive data? SQL logins or Windows auth? Is xp\_cmdshell enabled? Linked servers? Login auditing level?
- [ ] Which service accounts run these servers, and where else are they used?

## Endpoints

- [ ] Which machines are affected, who uses them, and are they still powered on?
- [ ] Is EDR on them and healthy? Any tamper alerts?
- [ ] Did a user open an attachment, run an installer, or approve something unusual?
- [ ] Are local admin rights common? Is LAPS deployed? Credential Guard?
- [ ] Any remote management tools installed that IT didn't approve?

## Lateral movement

- [ ] Is RDP, WinRM, WMI or SMB admin access allowed between workstations?
- [ ] Which admin tools are normally used (PsExec, PowerShell remoting, SCCM, RMM)?

## Ransomware

- [ ] When were the first encrypted files or ransom notes seen, and on which machines?
- [ ] What's the ransom note name and extension added to files?
- [ ] Are backups intact? When was the last good backup, and is it offline or immutable?
- [ ] Were shadow copies deleted? Any backup consoles or repositories touched?
- [ ] Has any data been confirmed taken, or a leak site post seen?
- [ ] Has anyone contacted the attacker?

## Access we need

- [ ] Read access to the SIEM or log store
- [ ] Defender for Endpoint and Defender for Identity read access (or equivalent EDR)
- [ ] A named contact who can collect from DCs and servers
- [ ] A secure way to receive large evidence files

## Evidence to request now

- [ ] Security, System and PowerShell logs from every DC in every affected domain
- [ ] Memory and triage collections (or full disk images) from the key affected hosts, before they're rebuilt
- [ ] Server logs: IIS, SQL ERRORLOG and default trace, Exchange logs, SharePoint ULS as relevant
- [ ] EDR device timelines and alerts for affected machines
- [ ] Firewall, VPN and proxy logs for the window
- [ ] A list of privileged group members and recent changes; GPO list with change dates
- [ ] Backup job history and status

## Agree before ending the call

- [ ] Don't power off or wipe affected machines until evidence is collected
- [ ] Who will make containment changes, and the coordinated cut-off time
- [ ] How evidence will be transferred
- [ ] Next check-in and out-of-hours contact
