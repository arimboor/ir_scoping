# Containment playbook: on-prem

Dec 12, 2026 · @joe

## How to use

Find the heading that matches what you found, then read the steps to the customer in order. Each finding has three time blocks: **immediate** (first hours), **short term** (days) and **long term** (weeks), plus what survives the steps. Steps are written to be said out loud; the investigation docs have the detail behind them. For anything that touches Entra or Azure, also open the cloud or hybrid playbook.

## Golden rules to say first

1. "Before we change anything, let's save the evidence: memory, disk and logs from the affected machines."
2. "Let's not tip off the attacker by changing things piecemeal. We'll plan the cut-off and do it in one go."
3. "Use a clean admin workstation and accounts the attacker hasn't touched for all containment work."
4. "Contain first, then remove persistence, then reset credentials, then watch for them coming back."
5. "If a domain controller is involved, we treat the whole forest as compromised."

## Compromised user or admin account

**Immediate**

- Disable the account, or reset its password twice if the business can't lose it.
- Log the user off everywhere and check which machines they're logged on to now.
- Remove the account from any privileged groups it shouldn't be in.

**Short term**

- List every machine the account logged on to during the window and triage them.
- Look for accounts, group changes, scheduled tasks or services the account created, and remove them.
- Reset passwords of other accounts that were used on the same machines.

**Long term**

- Separate admin accounts from everyday accounts, and use tiered admin so domain admins only log on to domain controllers.
- Deploy LAPS for local admin passwords.

**What survives:** Kerberos tickets already issued (up to 10 hours by default), any backdoor accounts it created, and certificates issued to it.

## Domain admin, DCSync or golden ticket

**Immediate**

- Treat the whole forest as compromised.
- Disable the compromised admin accounts and any account that did replication from a non-domain controller.
- Isolate the machines the attacker used to reach the domain controllers.

**Short term**

- Reset the krbtgt password twice, waiting at least the maximum ticket lifetime (usually 10 hours) between the two resets, in every affected domain.
- Reset every tier 0 account, every service account and the Directory Services Restore Mode password on each domain controller.
- Compare privileged groups against a known-good list and remove anything new; check AdminSDHolder, delegation settings and SID history.
- Remove any replication rights granted to accounts that aren't domain controllers.

**Long term**

- Consider a full forest recovery if domain controllers themselves were compromised and you can't be sure they're clean.
- Use privileged access workstations, tiered admin and Protected Users for admins.
- Deploy Defender for Identity on every domain controller.

**What survives:** golden tickets until krbtgt is reset twice; silver tickets until each service account is reset; changed ACLs, delegation and SID history until removed.

## Kerberoasted or AS-REP roasted accounts

**Immediate**

- Reset those service accounts with long random passwords.

**Short term**

- Turn Kerberos pre-authentication back on for any account that has it off.
- Check where those service accounts logged on after the roasting.

**Long term**

- Move service accounts to group managed service accounts, and allow only AES encryption.

## Multiple domains or forest trusts

**Immediate**

- If a child domain is compromised, treat the forest root as compromised too.
- Consider pausing a forest trust to a compromised forest until it's clean.

**Short term**

- Reset krbtgt twice in each affected domain and reset the trust passwords on both sides.
- Remove unknown trusts and foreign accounts in privileged groups; turn SID filtering and selective authentication back on where they were turned off.

**What survives:** forged tickets from other domains, stolen trust keys, SID history.

## Certificate Services (ADCS) abuse

**Immediate**

- Revoke every certificate the attacker requested and publish a new revocation list straight away.
- Disable or unpublish the vulnerable certificate templates.

**Short term**

- Turn off web enrollment over HTTP, or require HTTPS with Extended Protection.
- Revert template and CA setting changes, including the setting that allows any requester to choose the subject name.
- If the CA's private key was stolen, plan a new CA and remove the old one from the trusted store; treat it as full forest compromise.

**Long term**

- Move domain controllers to strong certificate mapping, and audit templates regularly.

**What survives:** issued certificates keep working after password resets until they expire or are revoked.

## Web shell or malicious module on IIS, SharePoint or Exchange

**Immediate**

- Take the server out of the load balancer or isolate it, after collecting memory, disk, IIS logs and config.
- Block the attacker's IP addresses at the firewall or WAF.

**Short term**

- Patch the vulnerability on every server of that role, not just the one you found.
- Copy and then remove web shells, malicious IIS modules and handler changes; hunt every web folder by creation time.
- Rotate every secret on the server: connection strings, service account passwords, API keys, cloud secrets and machine keys.
- **SharePoint:** rotate machine keys for every web app and restart IIS on every farm server; patching alone doesn't fix stolen keys.
- **Exchange:** remove mailbox export requests and the export role from unexpected accounts; check and remove any domain permissions Exchange groups were given; reset krbtgt if DCSync followed.

**Long term**

- Rebuild the server from a clean image rather than cleaning it in place.
- Turn on full IIS logging, forward logs off the server, and alert on the web worker process starting command shells.

**What survives:** stolen machine keys, stolen connection strings and cloud secrets, and anything the attacker did with the server's accounts elsewhere.

## SQL Server compromise (xp\_cmdshell, jobs, stolen logins)

**Immediate**

- Turn off xp\_cmdshell, CLR and OLE Automation if they were enabled.
- Disable the compromised SQL logins and block the source hosts.

**Short term**

- Script out and remove malicious Agent jobs, triggers, startup procedures and assemblies.
- Remove unknown logins and sysadmin members; change or remove linked server credentials.
- Change the SQL service account password, and rotate every application connection string.
- Find where any database backups or exports were written and secure them.

**Long term**

- Use Windows authentication or managed identities instead of SQL logins where possible; turn on login auditing for success and failure.

**What survives:** connection strings stored in applications, credentials stored for linked servers, and data already copied out.

## Compromised Windows endpoint or server

**Immediate**

- Isolate it in Defender for Endpoint, after capturing memory if possible.
- Block the malicious file hash and any attacker IPs or domains.

**Short term**

- Remove persistence: services, scheduled tasks, Run keys, WMI subscriptions, sideloaded DLLs and remote access tools; remove them all at once, since attackers usually set more than one.
- Reset every account that logged on to the machine during the window.
- Hunt the same file names, paths and hashes across the estate.

**Long term**

- Reimage rather than clean, especially after credential theft, drivers or injected code.
- Restrict remote admin protocols (RDP, WinRM, WMI, admin shares) to admin workstations only.

**What survives:** credentials stolen from memory, browser cookies and tokens (see the cloud playbook), and data already copied out.

## Lateral movement in progress (PsExec, WMI, PowerShell remoting, RDP)

**Immediate**

- Disable the accounts being used to move.
- Block the protocols between workstations at the firewall (SMB, RPC, WinRM, RDP), keeping admin paths only from admin workstations.

**Short term**

- Follow the path host by host and triage each destination, highest privilege first.
- Remove services, tasks and WMI subscriptions created on the destinations.

## Ransomware

**Immediate**

- Stop the spread: isolate network segments, disable the deployment method (the GPO, scheduled task or service pushing it), and disable the accounts being used.
- Leave at least one encrypted machine untouched for analysis; don't wipe anything yet.
- Check that backups are safe: take an offline or immutable copy out of reach right now.

**Short term**

- Find patient zero and how the attacker got in, so the way back is closed before restoring.
- Reset krbtgt twice and all tier 0 credentials before bringing restored systems back online.
- Restore only from backups taken before the intrusion started, not just before the encryption, and scan them first.
- Work out what data was taken before encryption, for notification.

**Long term**

- Keep at least one backup copy offline or immutable, with credentials that aren't domain credentials.
- Treat backup servers and their accounts as tier 0.

**What survives:** attacker persistence in backups taken after the intrusion, stolen data, and any credentials not reset.

## Long-term hardening checklist

- [ ] Tiered admin model and privileged access workstations
- [ ] LAPS on every workstation and server
- [ ] Group managed service accounts with AES only
- [ ] Protected Users for admins; Credential Guard and LSA protection on endpoints
- [ ] Defender for Identity on all domain controllers; Defender for Endpoint everywhere
- [ ] Advanced audit policy, PowerShell logging and larger log sizes, forwarded to a central store
- [ ] Remote admin protocols restricted to admin workstations
- [ ] Certificate templates audited; strong certificate mapping enforced
- [ ] Internet-facing servers patched quickly and monitored for web worker child processes
- [ ] Offline or immutable backups tested regularly
