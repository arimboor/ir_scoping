# Containment playbook: cloud (Entra, Microsoft 365, Azure)

Dec 12, 2026 · @joe

## How to use

Find the heading that matches what you found and read the steps to the customer. Each step is one sentence to say out loud, with a command and a Microsoft Learn link under it where useful. Commands use Microsoft Graph PowerShell, Exchange Online PowerShell and Azure CLI; replace the values in angle brackets. Command syntax and Learn URLs change, so check them before sending to a customer.

## Golden rules to say first

1. "Let's export the sign-in, audit and activity logs before we change anything; portal retention is short."
2. "Disabling an identity stops new tokens, but stolen keys, SAS tokens and publishing profiles keep working, so we rotate those too."
3. "We plan the cut-off and do it together, so the attacker can't switch to a backup method mid-way."
4. "Contain, remove persistence, rotate, then watch for re-entry."

## Compromised user account

**Immediate**

- Revoke the user's sessions so every refresh token stops working.

```powershell
Revoke-MgUserSignInSession -UserId <upn>
```

[Revoke user access in Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)

- Reset the password, and block sign-in if the user doesn't need access during the investigation.

```powershell
Update-MgUser -UserId <upn> -AccountEnabled:$false
```

- Remove any MFA methods the attacker added, then have the user re-register.

```powershell
Get-MgUserAuthenticationMethod -UserId <upn>
```

**Short term**

- Check what the user did: mailbox rules, forwarding, file sharing (Microsoft 365 section below) and any Azure actions.
- Block the attacker IPs with a conditional access named location.
- Disable any device the attacker registered for the user.

**Long term**

- Require phishing-resistant MFA for admins and compliant devices for sensitive apps; block legacy authentication and device code flow where it isn't needed.

**What survives:** access tokens already issued (up to about an hour, longer with continuous access evaluation tokens unless revoked), OAuth apps the user consented to, and anything they changed.

## Compromised service principal or app registration

**Immediate**

- Find which credential was used (key ID in the service principal sign-in logs), then remove it.

```bash
az ad app credential list --id <appId> --cert
az ad app credential list --id <appId>
az ad app federated-credential list --id <appId>
az ad app credential delete --id <appId> --key-id <keyId>
```

- If you can't tell which credential, disable the service principal so it can't get new tokens.

```powershell
Update-MgServicePrincipal -ServicePrincipalId <spObjectId> -AccountEnabled:$false
```

- Remove its Azure role assignments and PIM eligibility while you investigate.

```bash
az role assignment list --assignee <appId> --all -o table
az role assignment delete --assignee <appId> --scope <scope>
```

**Short term**

- Remove any owners, credentials or federated credentials added during the window.
- Rotate every key and secret the service principal pulled (Azure section below).
- Restrict the service principal to known IPs with conditional access for workload identities, if licensed.

[Conditional access for workload identities](https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity)

**Long term**

- Replace secrets with managed identities or tightly scoped federated credentials; give least privilege; keep non-production identities out of production.

**What survives:** access tokens already issued (about an hour), and every key, SAS or publishing profile it retrieved.

## Malicious OAuth app or consent grant

**Immediate**

- Disable the app's service principal, then remove its delegated and application permissions.

```powershell
Get-MgOauth2PermissionGrant -Filter "clientId eq '<spObjectId>'" | Remove-MgOauth2PermissionGrant
Get-MgServicePrincipalAppRoleAssignment -ServicePrincipalId <spObjectId> | ForEach-Object { Remove-MgServicePrincipalAppRoleAssignment -ServicePrincipalId <spObjectId> -AppRoleAssignmentId $_.Id }
```

[Review permissions granted to enterprise apps](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-application-permissions)

**Short term**

- Check what the app read in the Unified Audit Log and Graph activity logs; scope the data.

**Long term**

- Restrict user consent to verified publishers and low-risk permissions, and turn on the admin consent workflow.

## Unexpected role grant or PIM activation

**Immediate**

- Remove the role assignment, and check who granted or approved it.

```powershell
Get-MgRoleManagementDirectoryRoleAssignment -Filter "principalId eq '<objectId>'"
Remove-MgRoleManagementDirectoryRoleAssignment -UnifiedRoleAssignmentId <id>
```

**Short term**

- Review every privileged role and PIM eligibility for changes in the window; check whether the granting admin is also compromised.

**Long term**

- Require approval and justification for privileged PIM activations, and alert on activations outside normal hours.

## Mailbox rules, forwarding or sending as the victim

**Immediate**

- Remove malicious inbox rules and mailbox forwarding.

```powershell
Connect-ExchangeOnline
Get-InboxRule -Mailbox <upn> | Format-List Name, Enabled, From, SubjectContainsWords, MoveToFolder, DeleteMessage, ForwardTo, RedirectTo
Remove-InboxRule -Mailbox <upn> -Identity "<rule name>"
Set-Mailbox <upn> -ForwardingSmtpAddress $null -ForwardingAddress $null -DeliverToMailboxAndForward $false
```

[Remove-InboxRule](https://learn.microsoft.com/en-us/powershell/module/exchange/remove-inboxrule)

- Remove delegations and send-as rights added by the attacker.

```powershell
Get-MailboxPermission <upn> | Where-Object { $_.IsInherited -eq $false }
Remove-MailboxPermission <upn> -User <delegate> -AccessRights FullAccess
```

**Short term**

- Purge phishing mails the account sent to internal recipients, and warn external contacts.
- Check for transport rules created by the attacker: `Get-TransportRule`.

**Long term**

- Block automatic external forwarding through the outbound spam policy; alert on new inbox rules.

## Files shared out or mass downloaded

**Immediate**

- Remove anonymous and external sharing links the attacker created, and revoke the user's sessions (identity section).

**Short term**

- Scope the files downloaded or shared for notification; restore deleted or overwritten files from the recycle bin, version history or Files Restore.

**Long term**

- Limit anonymous links and external sharing at tenant or site level; apply sensitivity labels to sensitive sites.

## eDiscovery or audit tampering

**Immediate**

- Remove eDiscovery and compliance roles from unexpected accounts; turn the Unified Audit Log back on if it was turned off.

```powershell
Get-AdminAuditLogConfig | Format-List UnifiedAuditLogIngestionEnabled
Set-AdminAuditLogConfig -UnifiedAuditLogIngestionEnabled $true
```

**Short term**

- Review every content search and export in the window, and what was downloaded.

## Storage keys or SAS stolen

**Immediate**

- Rotate both account keys, one at a time if apps depend on them; this also kills SAS tokens signed with them.

```bash
az storage account keys renew -g <rg> -n <account> --key key1
az storage account keys renew -g <rg> -n <account> --key key2
```

[Manage storage account access keys](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage)

- If user delegation SAS was abused, revoke the delegation keys.

```bash
az storage account revoke-delegation-keys -g <rg> -n <account>
```

**Short term**

- Turn off public blob access and restore network rules; move apps to Entra auth.

```bash
az storage account update -g <rg> -n <account> --allow-blob-public-access false --default-action Deny
```

**Long term**

- Disallow shared key access once apps use Entra auth (`--allow-shared-key-access false`); turn on storage resource logs and Defender for Storage.

**What survives:** data already downloaded; SAS tokens signed with keys you didn't rotate.

## Web app publishing profile or function keys stolen

**Immediate**

- Turn off FTP and SCM basic authentication so stolen publishing credentials stop working.

```bash
az resource update -g <rg> --name ftp --namespace Microsoft.Web --resource-type basicPublishingCredentialsPolicies --parent sites/<app> --set properties.allow=false
az resource update -g <rg> --name scm --namespace Microsoft.Web --resource-type basicPublishingCredentialsPolicies --parent sites/<app> --set properties.allow=false
```

[Disable basic authentication in App Service deployments](https://learn.microsoft.com/en-us/azure/app-service/configure-basic-auth-disable)

- Renew function master and host keys.

```bash
az functionapp keys set -g <rg> -n <app> --key-type masterKey --key-name master
```

**Short term**

- Check deployment history, Kudu logs and file changes for web shells or code changes; revert app settings changed by the attacker; rotate secrets stored in app settings.

**Long term**

- Deploy only through pipelines with managed or federated identities; keep basic auth off.

## Run Command or extensions used on VMs

**Immediate**

- Collect evidence from the VM first (Run Command plugin folders, event logs), then isolate it in Defender for Endpoint.
- Remove the attacker's access to run commands by removing their role (identity section).

**Short term**

- Remove unknown extensions and managed Run Command resources; reset local admin passwords; remove local accounts the attacker created.

```bash
az vm extension list -g <rg> --vm-name <vm> -o table
az vm extension delete -g <rg> --vm-name <vm> -n <extension>
az vm run-command list -g <rg> --vm-name <vm> -o table
```

**Long term**

- Limit who holds Virtual Machine Contributor and similar roles; alert on Run Command and extension writes.

## Automation runbooks, webhooks or ARM deployments

**Immediate**

- Disable schedules and delete webhooks; a webhook can be called without signing in.

```bash
az automation runbook list -g <rg> --automation-account-name <aa> -o table
az automation schedule update -g <rg> --automation-account-name <aa> -n <schedule> --is-enabled false
```

**Short term**

- Export runbook code for evidence, then remove malicious runbooks; review each ARM deployment's history and delete what it created.

```bash
az deployment group list -g <rg> -o table
az deployment operation group list -g <rg> -n <deployment> -o table
```

## Key Vault secrets read

**Immediate**

- Remove access policies or role assignments the attacker added; close network access.

```bash
az keyvault delete-policy -n <vault> --object-id <objectId>
az keyvault update -n <vault> --default-action Deny
```

**Short term**

- Rotate every secret that was read, then check its target system for misuse; revoke and reissue exposed certificates.

**Long term**

- Move vaults to Azure RBAC, keep purge protection on, turn on audit logs.

[Azure Key Vault soft-delete overview](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview)

## Azure AI or AI Search keys stolen (LLMjacking)

**Immediate**

- Regenerate the AI service keys and the AI Search admin keys.

```bash
az cognitiveservices account keys regenerate -g <rg> -n <account> --key-name key1
az search admin-key renew -g <rg> --service-name <search> --key-kind primary
```

- Lower deployment capacity or remove rogue deployments; restore content filter settings.

**Short term**

- Turn off local (key) auth and move apps to Entra auth; rotate secrets in Foundry project connections.

[Disable local authentication in Azure AI services](https://learn.microsoft.com/en-us/azure/ai-services/disable-local-auth)

**Long term**

- Set budgets and alerts on token usage; use private endpoints; turn on AI service diagnostic logs.

## AKS cluster compromise

**Immediate**

- Rotate cluster certificates if admin credentials were pulled (this restarts nodes; plan it).

```bash
az aks rotate-certs -g <rg> -n <cluster>
```

[Rotate certificates in AKS](https://learn.microsoft.com/en-us/azure/aks/certificate-rotation)

- Restrict API server access to known IPs.

```bash
az aks update -g <rg> -n <cluster> --api-server-authorized-ip-ranges <cidr>
```

**Short term**

- Disable local accounts so only Entra auth works; remove malicious pods, DaemonSets, CronJobs and role bindings; rotate Kubernetes secrets.

```bash
az aks update -g <rg> -n <cluster> --disable-local-accounts
```

**Long term**

- Use workload identity with least privilege, network policies and Defender for Containers; turn on kube-audit.

## Arc servers used for execution

**Immediate**

- Remove the attacker's roles on the Arc machines; isolate the servers that ran commands.

**Short term**

- On each Arc server, restrict extensions to an allowlist so Azure can't push arbitrary code.

```powershell
azcmagent config set extensions.allowlist "Microsoft.Azure.Monitor/AzureMonitorWindowsAgent,Microsoft.Azure.AzureDefenderForServers/MDE.Windows"
```

[Extension security for Arc-enabled servers](https://learn.microsoft.com/en-us/azure/azure-arc/servers/security-extensions)

## Destruction or ransomware in Azure

**Immediate**

- Re-enable soft delete, versioning and immutability before anything else is deleted; put delete locks on backup vaults and critical storage.

```bash
az lock create --name do-not-delete --lock-type CanNotDelete -g <rg>
```

**Short term**

- Restore from soft delete, versions or backups taken before the intrusion; restore deallocated or deleted resources.

**Long term**

- Use Resource Guard (multi-user authorization) on backup vaults; separate backup admin identities.

## Long-term hardening checklist

- [ ] Phishing-resistant MFA for admins; block legacy auth and device code flow where not needed
- [ ] Conditional access for workload identities on service principals
- [ ] Managed or federated identities instead of secrets; least privilege
- [ ] User consent restricted; admin consent workflow on
- [ ] Shared key and local auth turned off on storage, AI services and Search where possible
- [ ] FTP and SCM basic auth off on App Service
- [ ] Key Vault on RBAC with purge protection
- [ ] Entra, Graph activity, Activity Log and resource logs sent to Log Analytics with long retention
- [ ] Alerts on listKeys, publishxml, Run Command, new credentials on apps, inbox rules and mass downloads
