# ARM logs in investigations: what they show, miss and connect to

Dec 12, 2026 · @joe

## What ARM is

Azure Resource Manager is Azure's management layer. Every request to create, change, delete or run something on a resource goes through it, whether from the portal, CLI, PowerShell, Terraform or an SDK. ARM checks the caller's RBAC role, then passes the request to the service. Using the resource itself, such as reading a blob or logging into a VM, is the data plane and goes around ARM.

## Log layers

- **Activity Log (the ARM layer):** control-plane writes, deletes and actions per subscription. On by default, kept 90 days unless exported. Categories: Administrative, Security, Policy, Service Health, Resource Health, Alert, Recommendation, Autoscale.
- **Tenant and management group activity:** actions above subscription level, such as elevate access, are logged at that scope, not in a subscription's log.
- **Resource changes:** Change Analysis or Resource Graph `resourcechanges` give before and after values for about 14 days.
- **Resource (diagnostic) logs:** not ARM. Data-plane activity inside each service, off by default, enabled per resource with diagnostic settings.
- **Entra logs:** not ARM. Sign-ins and audit, the identity layer.
- **Reads:** customers' Activity Log holds no ARM reads, so recon is normally invisible to them.

## Hierarchy and why it matters

Tenant → management groups (optional) → subscriptions → resource groups → resources. A role assigned at any level applies to everything below it.

- **Tenant:** the identity boundary. Find which tenant the bad identity belongs to; reaching another tenant needs a guest account, a multi-tenant app or Lighthouse.
- **Subscription:** the billing and access boundary, each with its own Activity Log. Pull logs for every subscription in scope.
- **Role scope:** decides the blast radius. A subscription-level role reaches every resource group under it.
- **Resource ID:** gives subscription, resource group, provider and type, name, and any child type and name, for example `/extensions/MDE.Windows`.

## Reading resources: what you can assume

- **A touched resource means a role at that scope or above.** Any write or action on it proves the identity had rights there, so check what else sits under the same scope.
- **A resource group is a container, not a wall.** Resources in one group usually belong to one app or team and share lifecycle. If the actor wrote to one resource in a group, assume they could see the rest, since customers can't see ARM reads.
- **Resources come in sets.** A VM implies disks, NICs, an NSG and often a managed identity. A web app implies an App Service plan, often storage and Key Vault references. A storage key opens every container, queue, table and file share in that account.
- **Names prove nothing; provider and type do.** `run-script-extension-ab12…` is a label. Check the provider and type in the resource ID or Resource Graph.
- **Child resources inherit their parent's place.** An extension or run command lives under its VM, so its subscription and group are the VM's.
- **A managed identity on a resource extends its reach.** Code run on that resource can use the identity's roles, so add the identity's scope to the blast radius.
- **Deleted resources stay in the logs.** A resource missing from the portal may still show its history, and a delete is itself impact.
- **Resource and caller can sit in different places.** The identity lives in one tenant; the resources it touched can span several subscriptions.

## Common resource types

What each type is, the ARM operations that matter most, and where the evidence ARM can't show lives. Operation names are shortened; match them with `has` in queries, since casing varies.

| Resource | Provider / type | High-risk ARM operations | Evidence beyond ARM |
| --- | --- | --- | --- |
| Virtual machine | Microsoft.Compute/virtualMachines | runCommand/action, extensions/write, write, delete, deallocate/action | MDE, Windows event logs, `C:\Packages\Plugins` |
| VM scale set | Microsoft.Compute/virtualMachineScaleSets | virtualMachines/runCommand/action, extensions/write | Same as VMs; AKS nodes live here |
| Arc server | Microsoft.HybridCompute/machines | runCommands/write, extensions/write | On-prem event logs, MDE |
| AKS cluster | Microsoft.ContainerService/managedClusters | listClusterAdminCredential/action, listClusterUserCredential/action, runCommand/action, write | kube-audit diagnostic logs, container logs |
| Azure SQL server and databases | Microsoft.Sql/servers | firewallRules/write, administrators/write, write (admin password), auditingSettings/write, databases/export/action | SQL auditing (logins, queries) |
| SQL Server on a VM | Microsoft.SqlVirtualMachine/sqlVirtualMachines | write, plus the VM's own operations | SQL Server logs and error log on the VM, xp\_cmdshell in MDE |
| Storage account | Microsoft.Storage/storageAccounts | listKeys/action, regenerateKey/action, listAccountSas/action, write (public access, network rules) | StorageBlobLogs, StorageFileLogs |
| Key Vault | Microsoft.KeyVault/vaults | accessPolicies/write, write (network, purge protection), delete | Key Vault AuditEvent logs |
| App Service / Function app | Microsoft.Web/sites | publishxml/action, config/list/action, config/write, host/listkeys/action, sourcecontrols/write | AppService logs, Kudu trace files, deployment history |
| Container App | Microsoft.App/containerApps | write, delete, listSecrets/action | ContainerAppConsoleLogs, system logs |
| Container Registry | Microsoft.ContainerRegistry/registries | listCredentials/action, write (admin user), tokens/write | Registry login and repository events |
| Automation account | Microsoft.Automation/automationAccounts | runbooks/write, webhooks/write, schedules/write, jobs/write | Job streams and runbook code |
| Logic App | Microsoft.Logic/workflows | write, listCallbackUrl/action | Workflow run history |
| API Management | Microsoft.ApiManagement/service | namedValues/listValue/action, listSecrets/action, users/token/action, write | Gateway logs (if enabled); direct management API bypasses ARM |
| Cosmos DB | Microsoft.DocumentDB/databaseAccounts | listKeys/action, listConnectionStrings/action, write | DataPlaneRequests logs |
| Azure OpenAI / AI services | Microsoft.CognitiveServices/accounts | listKeys/action, deployments/write | Request and audit diagnostic logs |
| Event Hubs / Service Bus | Microsoft.EventHub, Microsoft.ServiceBus | authorizationRules/listKeys/action | Runtime and audit logs |
| Network | Microsoft.Network (NSGs, public IPs, NICs, VNets) | securityRules/write, publicIPAddresses/write, networkInterfaces/write | NSG or VNet flow logs, firewall logs |
| Managed identity | Microsoft.ManagedIdentity/userAssignedIdentities | write, federatedIdentityCredentials/write | Managed identity sign-in logs |
| Recovery Services vault | Microsoft.RecoveryServices/vaults | protection removed, soft delete or immutability changed, vault delete | Backup reports and alerts |

The pattern to watch across all of them: `listKeys`, `listCredentials`, `listSecrets` and `publishxml` hand over credentials whose later use never appears in ARM.

Deeper guides for specific services: Azure Storage, Key Vault, Azure AI (Foundry, Azure OpenAI, AI Search), Azure Arc, AKS and Microsoft Graph activity logs each have their own investigation doc.

## What ARM shows

- **Who:** user, service principal or managed identity, with object ID and app ID
- **From where:** caller IP and token claims
- **When:** a precise timeline of every write, delete and action
- **What was touched:** subscription, resource group and resource
- **Credential access:** listKeys, publish profiles, Key Vault policy and role changes
- **Execution and persistence:** Run Command, extensions, runbooks, webhooks and template deployments
- **Impact:** deletes, deallocates, config and network changes

## What ARM can't see

- **Inside the VM:** processes, logons, files. Use MDE or Windows event logs.
- **Data-plane access:** blob downloads, Key Vault secret reads, SQL queries. Needs resource logs.
- **Script contents:** Run Command and Custom Script calls are logged, not what they ran.
- **Kudu, FTP and Web Deploy:** activity with stolen publishing credentials bypasses ARM.
- **How the token was obtained:** credential type, key ID, MFA and failures are in Entra sign-ins.
- **What changed:** request bodies are often missing, so no before and after values.
- **Reads and recon:** not in the customer-facing Activity Log.
- **Long history:** 90 days unless exported.
- **Use of stolen keys:** once a key or publish profile is taken, its later use never touches ARM.

## Correlation: sign-in logs

- **Identity:** join ARM `principalOid` and app ID to the sign-in's service principal ID and app ID.
- **IP:** ARM caller IP should match the sign-in IP.
- **Time window:** ARM calls fall within about an hour of a sign-in, longer with CAE.
- **Token ID:** the `uti` claim in ARM matches the sign-in's unique token identifier, a one-to-one link.
- **Credential:** the sign-in shows credential type and key ID; ARM never does.
- **Resource:** a sign-in for Azure Resource Manager should be followed by ARM calls; tokens for Key Vault, Graph or App Service point to those logs.
- **All four tables:** interactive, non-interactive, service principal and managed identity sign-ins.

## Correlation: Entra audit logs

- **Credential changes:** a new secret, certificate or federated credential just before ARM activity points to how access was gained.
- **Role activations:** a PIM activation or role assignment before ARM writes explains the permission.
- **Initiator:** check whether whoever made the change also appears as an ARM caller.
- **New identities:** apps, service principals or users created, then appearing as ARM callers, can be persistence.
- **Consent and permissions:** Graph permissions or consent widen reach beyond ARM.
- **Timing:** one timeline shows cause and effect.

## Correlation: VM and endpoint logs

- **Run Command:** ARM runCommand is followed by the extension handler starting PowerShell or cmd as SYSTEM; in MDE, look for processes under the RunCommand plugin.
- **Script contents:** `C:\Packages\Plugins` for scripts and output, `C:\WindowsAzure\Logs` for handler logs.
- **Extensions:** an extension write should match the guest agent downloading and running it.
- **Account changes:** VMAccess shows on the VM as events 4720, 4724, 4732.
- **Logons:** after Run Command or VMAccess, look for 4624 type 10 from attacker IPs.
- **Defender tampering:** an MDE extension delete should line up with the sensor going offline.
- **Timing:** allow a minute or two between the ARM call and the first process.

## Correlation: data-plane logs

- **Key Vault:** access policy or RBAC change in ARM, then SecretGet or SecretList in Key Vault logs.
- **Storage:** listKeys in ARM, then key-authenticated blob reads or lists in StorageBlobLogs.
- **SQL:** firewall or admin changes in ARM, then logins and queries in SQL audit.
- **App Service:** publishxml in ARM, then FTP, Web Deploy or Kudu activity; Kudu trace files under `D:\home\LogFiles\kudu\trace` often exist without diagnostics.
- **Function apps:** host listKeys in ARM, then invocations using the master key.
- **Caveat:** only exists if diagnostic settings were on before the incident.

## Correlation: network logs

- **NSG and firewall changes:** a rule opening a port shows as new inbound traffic in NSG or VNet flow logs.
- **Public IPs:** a public IP attached in ARM, then traffic to it.
- **Attacker IPs:** search ARM caller IPs in flow and firewall logs for direct connections to workloads.
- **Lateral movement:** flow logs show VM-to-VM traffic, for example web to SQL.
- **Exfiltration:** large outbound flows soon after ARM activity.
- **Caveat:** must have been enabled beforehand; shows connections, not content.

## Correlation: on-prem (Arc and hybrid)

- **Arc servers:** `Microsoft.HybridCompute` Run Command or extension writes in ARM should match process activity on the on-prem server (Azure Connected Machine agent, `himds`, extension handler processes) in its event logs or MDE.
- **On-prem to Azure:** credentials or secrets stolen from on-prem servers (connection strings, service principal secrets) used as ARM callers from attacker IPs.
- **Azure to on-prem:** ARM access to Arc servers, VPN gateways or site-to-site connections opens a path into the on-prem network; check firewall and DC logs for traffic from those resources.
- **Synced admins:** an ARM caller that is a synced user ties ARM activity to that user's AD account and on-prem logons.

## Commonly abused Azure roles

| Role | What an attacker can do with it |
| --- | --- |
| Owner | Everything, including granting roles to themselves or a new identity for persistence |
| User Access Administrator / RBAC Administrator | Grant any role, including Owner; often overlooked because it holds no resource rights itself |
| Contributor | Change or delete anything, run code on VMs, list keys, pull publish profiles, deploy templates; cannot grant roles |
| Virtual Machine Contributor | Run Command, extensions and VMAccess, so code as SYSTEM and local admin resets |
| Website Contributor | publishxml and app settings, so deployment credentials and connection strings |
| Storage Account Contributor | listKeys, so full data access through the account key |
| Key Vault Contributor | Change access policies on access-policy vaults and grant itself secret access |
| Automation Contributor | Create or edit runbooks that run as the Automation account's identity |
| Managed Identity Operator | Attach a user-assigned identity to a resource it controls and inherit that identity's roles |
| Reader | Full recon of the estate; normally no data access, but enough to map targets |
| Custom roles with wildcards | `*/action` or `*/write` grants often include listKeys or runCommand without anyone noticing |

## How to think about scope

The question is always: everything under this scope, now and later, is within reach.

- **Resource scope:** reach is that resource, plus whatever its keys, publish profile or managed identity open. Smallest blast radius, but check the identity on it.
- **Resource group scope:** every resource in the group, including ones created after the grant. Contributor here can list keys on every storage account, pull every publish profile and run code on every VM in the group.
- **Subscription scope:** everything in the subscription, plus the ability to create new resources such as VMs for persistence or mining, deploy templates, and change diagnostic settings or Defender plans. Treat every secret-holding resource as exposed.
- **Management group or root scope:** every subscription underneath, including future ones. Treat as estate-wide.

### Questions to ask for any role found

- When was it assigned, by whom, and was it active or a PIM activation?
- Is it direct or inherited from a higher scope?
- Can it grant roles (Owner, User Access Administrator, RBAC Administrator)? If so, look for new assignments as persistence.
- Contributor can attach user-assigned managed identities in its scope. Does any identity there hold wider roles, giving a path to escalate?
- Does the same identity also hold Entra roles or Graph permissions, extending reach beyond Azure resources?
- Is the role broader than the identity's job needs? Over-permission is a finding even if it wasn't abused.

## Blast radius: confirmed impact vs potential exposure

Keep the two apart in the report. The blast radius is the larger of what the logs show and what the role allowed, plus whatever stolen keys open.

### Confirmed impact (logs show it happened)

- Resources with writes, deletes or actions by the bad identity or IPs
- Keys, publish profiles and secrets retrieved (listKeys, publishxml, host listKeys)
- VMs where Run Command or extensions ran, with matching activity on the VM
- Resources deleted or deallocated
- Role, network, Automation or logging changes made by the actor
- Data-plane access proven in resource logs

### Potential exposure (role or stolen access allowed it)

- Every resource within the identity's role scope, even with no log entry, since customers can't see ARM reads
- Anything reachable with the stolen keys or publishing credentials, outside ARM's view
- Resources the compromised VMs can reach through their managed identity or network
- Other subscriptions or tenants where the identity or its credential also has access
- Data-plane resources with no diagnostic logs, where access can't be ruled in or out

### What to do with each

- **Confirmed:** contain, rotate, restore and report as fact.
- **Potential:** rotate secrets and keys as a precaution, prioritise anything holding credentials or sensitive data, and report as at risk, not compromised.

## Ransomware and destruction in Azure

- **Backups first:** Recovery Services or Backup vault changes in ARM: protection stopped, backup data deleted, soft delete or immutability turned off, vault deleted.
- **Storage:** soft delete or versioning turned off, lifecycle rules set to delete, mass blob deletes, account keys listed then data overwritten (data-plane logs needed).
- **VMs and disks:** disks deleted or snapshotted then exported; VMs encrypted from inside via Run Command or extensions; mass deallocates or deletes.
- **Defenses:** Defender plans turned off, diagnostic settings deleted, locks removed just before destruction.
- **Containment additions:** re-enable soft delete and immutability before anything else; use resource locks on vaults and critical storage; restore from backups verified to predate the intrusion; use multi-user authorization (Resource Guard) on vaults.

## Containment: if you see this, do this

### Identity

- **Bad principal making ARM calls** → disable it (or remove its credentials), remove its role assignments, and keep the object for evidence.
- **New role assignments made by the actor** → remove them, and check every scope up to the management group.
- **Inherited access** → fix the assignment at the scope it comes from, not on the resource.

### Credentials and keys

- **listKeys on storage, Cosmos DB, Event Hubs or AI services** → rotate both keys, revoke SAS, move apps to Entra auth where possible.
- **publishxml or publishingcredentials** → reset the publish profile, turn off FTP and SCM basic auth publishing.
- **host listKeys on a Function app** → renew the master and host keys.
- **listCredentials on Container Registry or AKS admin credentials** → rotate registry credentials, rotate AKS cluster certificates, turn off local accounts.
- **Key Vault access policy changes** → revert them, then rotate every secret the actor could have read.

### Compute

- **Run Command, Custom Script or VMAccess on a VM** → collect evidence first (disk snapshot, `C:\Packages\Plugins`, event logs), then isolate in MDE.
- **Unknown extensions** → remove them after collecting their settings and logs.
- **New or reset local accounts** → disable them and reset local admin passwords.
- **Arc machines touched** → treat as on-prem compromise and involve the on-prem team.

### Persistence

- **Automation runbooks, webhooks or schedules** → disable the schedules, delete the webhooks, export runbook code for evidence.
- **Template deployments** → review the deployment history and remove what it created.
- **New user-assigned identities or federated credentials** → delete them and check what they were attached to.
- **Logic Apps or functions added or changed** → disable and review.

### Network

- **Ports opened in NSGs or firewalls** → revert the rules.
- **New public IPs** → detach them.
- **Attacker IPs** → block them at the firewall and in storage, Key Vault and SQL network rules.

### Logging and protection

- **Diagnostic settings removed** → restore them.
- **Defender plans or security settings turned off** → turn them back on.
- **Locks or policies removed** → put them back.
- **Short retention** → export the Activity Log now so it isn't lost after 90 days.

### Impact

- **Resources deleted** → restore from backup or soft delete, and check whether recovery is still possible.
- **VMs deallocated** → confirm with the owner before restarting, in case they're part of the evidence.
- **Backup protection removed or soft delete turned off** → re-enable at once, before anything else is deleted.

### Order

1. Preserve evidence: export logs, snapshot disks, save runbook and extension settings.
2. Cut access: disable the identity, remove roles, block IPs.
3. Rotate: keys, publish profiles, secrets, SAS.
4. Remove persistence: runbooks, webhooks, extensions, new identities.
5. Watch for re-entry: alert on the identity, the IPs and the key operations above.
