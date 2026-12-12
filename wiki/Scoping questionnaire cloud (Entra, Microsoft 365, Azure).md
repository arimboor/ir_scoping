# Scoping questionnaire: cloud (Entra, Microsoft 365, Azure)

Dec 12, 2026 · @joe

## How to use

Ask the first-call questions on every incident, then only the sections that match what's in scope. Questions are written to be read out. Answers feed the matching investigation doc and the log enablement guide; anything the customer can't answer becomes an open question in the report.

## First-call questions (every incident)

### What happened

- [ ] What did you see that made you think something was wrong, and when?
- [ ] Who noticed it: a user, an alert, a partner, Microsoft, or a third party?
- [ ] What is the earliest suspicious activity you know of, and the most recent?
- [ ] Is it still happening now?
- [ ] Which accounts, apps, subscriptions or resources do you believe are affected?
- [ ] Have you seen any IP addresses, app IDs, file names or emails you think belong to the attacker?

### What's been done

- [ ] What have you already changed: passwords reset, accounts disabled, keys rotated, resources deleted?
- [ ] Has anyone exported logs or taken snapshots yet? Where are they?
- [ ] Is anyone else involved: another IR firm, insurer, law enforcement, Microsoft support?

### Business context

- [ ] What matters most: stopping the attacker, keeping services running, knowing what data was taken, or meeting a reporting deadline?
- [ ] Is regulated or personal data involved (payment, health, customer records)? Any notification deadlines?
- [ ] Who are the decision makers and technical contacts, and how do we reach them out of hours?
- [ ] Is it safe to talk over email and Teams, or could the attacker be reading them?

## Environment and licensing

- [ ] How many tenants do you have, and which are in scope? Any partner (GDAP or Lighthouse) access into them?
- [ ] How many subscriptions and management groups, and which hold the affected resources?
- [ ] Which Entra licence: free, P1 or P2? Which Microsoft 365 licence: E3, E5 or other? Audit Premium?
- [ ] Which Defender products are on: Defender for Endpoint, Identity, Office 365, Cloud Apps, Cloud (and which plans)?
- [ ] Do you use Microsoft Sentinel or another SIEM? Which workspace, and what retention?
- [ ] Is AD synced to Entra? If yes, see the hybrid questionnaire.

## Log availability

| Log | Ask | Why it matters |
| --- | --- | --- |
| Entra sign-in and audit logs | Are they sent to Log Analytics or storage, and since when? | Portal keeps only 7 or 30 days |
| Service principal and managed identity sign-ins | Are those categories ticked in the diagnostic setting? | Often missed; needed for app compromises |
| Microsoft Graph activity logs | Turned on? Since when? | Only record of what a token read through Graph |
| Azure Activity Log | Exported for every subscription? Retention? | 90 days by default |
| Resource logs (Key Vault, Storage, App Service, SQL, AI, AKS) | Which resources have diagnostic settings, and to where? | Off by default; data access is invisible without them |
| Unified Audit Log | Is ingestion on? Any changes to audit settings recently? | Mailbox and file activity |
| Defender XDR | How long is Advanced Hunting data kept, and is it streamed anywhere? | 30 days in hunting |
| NSG or VNet flow logs, Azure Firewall | On for the affected networks? | Network movement and exfiltration |

- [ ] Has anyone changed or deleted diagnostic settings, audit settings or retention recently?
- [ ] Can you export logs now, before anything rolls over? (see the log enablement guide)

## Compromised user

- [ ] Which user, and what roles do they hold in Entra and Azure?
- [ ] Which MFA methods do they normally use? Any recent MFA resets or new methods?
- [ ] Do they use managed devices? Any personal devices or unmanaged browsers?
- [ ] Did they report a suspicious email, link, MFA prompt, device code request or help desk call?
- [ ] Which countries, networks and VPNs do they normally sign in from?
- [ ] Do they use legacy protocols (IMAP, POP, SMTP auth) or third-party mail apps?

## Compromised service principal or app

- [ ] Which app ID and service principal? Single-tenant or multi-tenant?
- [ ] What is the app for, who owns it, and where does it run (App Service, pipeline, server, GitHub, another cloud)?
- [ ] Which credentials does it have: secrets, certificates, federated credentials? Where is each stored and who can access it?
- [ ] Which Azure roles does it hold, at which scopes? Any PIM eligibility?
- [ ] Which Graph or other API permissions does it have, and were they consented by an admin?
- [ ] What IPs or regions does it normally sign in from?

## OAuth apps and consent

- [ ] Can users consent to apps themselves? Is the admin consent workflow on?
- [ ] Any new enterprise apps or consent grants you don't recognise?

## Roles and privileged access

- [ ] Who holds Global Admin, Privileged Role Admin, Application Admin and similar roles? Are any synced from AD?
- [ ] Is PIM in use? Who approves activations?
- [ ] Any break-glass accounts? Were they used?
- [ ] Which conditional access policies are in place, and which accounts or locations are excluded?

## Microsoft 365

- [ ] Which mailboxes are involved? Any executives, finance or shared mailboxes?
- [ ] Any reports of strange emails sent from the account, missing replies, or payment change requests?
- [ ] Is external auto-forwarding allowed?
- [ ] Which SharePoint sites or OneDrives hold sensitive data? Is anonymous sharing allowed?
- [ ] Is Teams external access or guest access on?
- [ ] Who has eDiscovery or compliance roles?

## Azure resources (general)

- [ ] Which resource groups and resources are affected? Are production and non-production separated by subscription?
- [ ] Are there resource locks, Azure Policy, or Defender for Cloud plans on the affected subscriptions?
- [ ] Has anything been deleted, deallocated or changed that the business needs back urgently?

## VMs and Arc servers

- [ ] Which VMs or Arc servers were touched? What do they run, and are they domain-joined?
- [ ] Is Defender for Endpoint on them? Can we isolate them?
- [ ] Who normally uses Run Command or extensions on them, and through which tools?
- [ ] Do the VMs have managed identities? Which roles do those identities hold?
- [ ] For Arc: is there an extension allowlist? Who can onboard machines?

## Storage

- [ ] Which storage accounts hold sensitive data? Is shared key access allowed? Is public blob access allowed?
- [ ] Are soft delete, versioning and immutability on?
- [ ] Which apps use the account keys or SAS, and where are those keys stored?

## Key Vault

- [ ] Which vaults are in scope? Access policies or Azure RBAC?
- [ ] Which identities are allowed to read secrets? Is purge protection on? Is the vault behind a firewall or private endpoint?
- [ ] What do the secrets unlock (databases, storage, service principals, third-party APIs)?

## App Service and Functions

- [ ] Which apps? Is FTP or SCM basic auth enabled? How are deployments done?
- [ ] What secrets live in app settings or connection strings?
- [ ] Are App Service logs (HTTP, audit, file audit) turned on? Can you pull Kudu trace files?

## Automation, Logic Apps and deployments

- [ ] Which Automation accounts exist, and what do their runbooks do? Any webhooks?
- [ ] Which identities run them?

## Azure SQL and Cosmos DB

- [ ] Is auditing on? Which logins and Entra identities have access? Any firewall rules open to the internet?

## Azure AI and AI Search

- [ ] Which AI services, Foundry projects and Search services exist? Is key (local) auth enabled?
- [ ] What data do the Search indexes and Foundry connections reach?
- [ ] Any unexpected spend or usage spikes? Are AI diagnostic logs on?

## AKS and container registry

- [ ] Which clusters? Entra-integrated, or local accounts enabled? Public API server?
- [ ] Is kube-audit (not just kube-audit-admin) sent to Log Analytics? Defender for Containers on?
- [ ] Which workload identities and what do they reach? Is the registry admin user enabled?

## Access we need

- [ ] Reader on the in-scope subscriptions and management groups
- [ ] Read access to the Log Analytics workspace or Sentinel
- [ ] Security Reader (or Global Reader) in Entra
- [ ] Security Reader in Defender XDR
- [ ] Audit log search in Purview
- [ ] A named contact who can run commands we can't (exports, role listings, credential listings)

## Evidence to request now

- [ ] Entra sign-in logs (all four types) and audit logs for the window, as JSON
- [ ] Azure Activity Log for every subscription in scope
- [ ] Unified Audit Log for affected users or the tenant
- [ ] Role assignments for affected identities: `az role assignment list --assignee <id> --all`
- [ ] App credential listings: `az ad app credential list --id <appId> [--cert]`, `az ad app federated-credential list --id <appId>`
- [ ] Resource logs that exist for Key Vault, Storage, App Service, AI and AKS
- [ ] Defender XDR incidents and device timelines for affected machines

## Agree before ending the call

- [ ] Who will make containment changes, and when (coordinated cut-off, not piecemeal)
- [ ] How evidence will be shared (secure location, not email if mail may be compromised)
- [ ] Next check-in time and out-of-hours contact
