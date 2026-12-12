# Scoping questionnaire: hybrid (AD and Entra)

Dec 12, 2026 · @joe

## How to use

Use alongside the cloud and on-prem questionnaires when AD is connected to Entra or servers are connected to Azure through Arc. Start with the first-call questions from either of those docs, then these.

## Hybrid setup

- [ ] How do users sign in to Entra: password hash sync, pass-through authentication, or federation with AD FS (or another identity provider)?
- [ ] Is Seamless SSO turned on?
- [ ] Which sync tool: Entra Connect Sync or Cloud Sync? Which version? Where do the servers run?
- [ ] Is password writeback on? Group or device writeback?
- [ ] Are devices hybrid Entra joined? Managed by Intune, Configuration Manager or both?
- [ ] Are any cloud admin roles (Global Admin, Privileged Role Admin and similar) held by accounts synced from AD?
- [ ] Are on-prem admin accounts synced to Entra at all?
- [ ] Are any on-prem servers connected through Azure Arc? Which ones, and who holds Arc roles?
- [ ] Is Exchange hybrid in place?
- [ ] Who can log on to the Entra Connect, AD FS and pass-through agent servers? Are they treated like domain controllers?

## Which direction did it go?

- [ ] Did the incident start on-prem, in the cloud, or don't you know yet?
- [ ] Have you seen the same accounts or IPs on both sides?
- [ ] Any unexpected password resets in AD that came from the cloud (writeback), or cloud changes made by the sync account?

## Entra Connect or Cloud Sync

- [ ] Any unusual logons to the sync server, new software, or changes to sync rules?
- [ ] Has the sync service account (MSOL\_ or the Cloud Sync gMSA) been seen anywhere other than the sync server?
- [ ] Any recent sync errors or changes to which objects sync?

## AD FS

- [ ] How many AD FS and Web Application Proxy servers? Is AD FS auditing on?
- [ ] When were the token-signing and token-decrypting certificates last changed? Is auto-rollover on?
- [ ] Any changes to relying party trusts or claim rules?
- [ ] Any recent federation or domain changes in Entra you didn't make?

## Pass-through authentication

- [ ] How many agents, and on which servers? Do you recognise all agents listed in Entra?

## Seamless SSO

- [ ] When was the AZUREADSSOACC key last rolled over?

## Devices

- [ ] Any reports of tokens or cookies stolen from hybrid joined devices (infostealers)?
- [ ] Any devices registered or joined recently that IT doesn't recognise?

## Logs specific to hybrid

| Log | Ask |
| --- | --- |
| AD FS admin and audit logs | Turned on and kept how long? |
| Entra Connect server Application and Security logs | Kept how long? |
| PTA agent logs | Available on each agent server? |
| Entra audit logs for the sync account and federation changes | Exported with the rest of the Entra logs? |
| DC logs for writeback resets (4724 by the sync account) | Included in the DC export? |

## Evidence to request now

- [ ] Triage collections from the Entra Connect, AD FS and PTA servers
- [ ] AD FS configuration export and certificate details
- [ ] Entra domain and federation settings, and the list of PTA agents
- [ ] List of synced accounts holding cloud admin roles

## Agree before ending the call

- [ ] Contain both sides together; on-prem resets before cloud session revokes for synced users
- [ ] Hybrid servers treated as tier 0 during the response
