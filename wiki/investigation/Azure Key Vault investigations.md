# Azure Key Vault investigations

Dec 12, 2026 · @joe

## Access models

| Model | Who can read secrets | Investigation note |
| --- | --- | --- |
| Azure RBAC (recommended) | Key Vault Secrets User, Secrets Officer, Administrator, and any custom role with data actions | Role assignments are ARM operations at vault, resource group, subscription or management group scope |
| Access policies (legacy) | Identities listed in the vault's access policies | Anyone with Contributor on the vault can edit access policies and grant themselves secret access |

Control plane (ARM) manages the vault; data plane (`vault.azure.net`) reads and writes secrets, keys and certificates. A Key Vault token in Entra sign-ins means data-plane access.

## Evidence sources

| Source | What it shows | Notes |
| --- | --- | --- |
| ARM Activity Log | Vault create, update, delete, purge; access policy changes; network and soft-delete settings; role assignments | On by default, 90 days |
| Key Vault AuditEvent (`AzureDiagnostics` or `AZKVAuditLogs`) | Every data operation: SecretGet, SecretList, KeySign, CertificateGet, with caller identity, IP and result | Off by default |
| Entra sign-ins | Tokens issued for Azure Key Vault | Service principal and user sign-ins |
| Defender for Key Vault | Alerts for unusual access, suspicious IPs, high-volume reads | If enabled |
| Metrics | ServiceApiHit and latency per operation | On by default; shows volume without detail |

## What these logs show and miss

- **Show:** who changed access and settings (ARM); every secret, key and certificate operation with identity and IP (AuditEvent); token issuance (Entra).
- **Miss:** secret reads if AuditEvent was off; what the attacker did with a secret afterwards (that's in the target service's logs); secrets cached inside apps.

## What you can assume

- **SecretList then many SecretGet from one identity** is harvesting.
- **An access policy or role added for an unexpected identity, followed by reads,** is an attacker granting themselves access.
- **Every secret read is a credential to rotate,** and its target (database, storage, API, service principal) is now in scope.
- **Soft delete or purge protection changes, then deletes or purges,** is destruction.
- **Key operations (KeySign, KeyUnwrap, KeyDecrypt) by unusual identities** can mean data decrypted or tokens signed, not just secrets read.

## Attack paths and evidence

| Attack | Evidence to look for |
| --- | --- |
| Access policy self-grant | `Microsoft.KeyVault/vaults/accessPolicies/write` or vault write adding a policy for an unexpected object ID; then SecretGet by that ID |
| RBAC grant | `roleAssignments/write` giving Key Vault Secrets User, Officer or Administrator at vault or higher scope |
| Secret harvesting | SecretList, then SecretGet for many secrets in minutes from one identity or IP |
| Compromised app identity | A service principal or managed identity that normally reads one secret reads all of them, or reads from new IPs |
| Network opened | Vault write changing networkAcls defaultAction to Allow, adding IP ranges, or enabling public network access; then reads from those IPs |
| Certificate and key theft | CertificateGet with exportable private keys; SecretGet on the certificate's secret; KeyBackup or KeyExport |
| Cryptographic misuse | KeySign, KeyDecrypt, KeyUnwrap by unusual identities |
| Destruction | Soft delete or purge protection turned off where possible; SecretDelete, KeyDelete in bulk; vault delete then purge |
| Logging removed | `Microsoft.Insights/diagnosticSettings/delete` on the vault |

## Correlation

- **Sign-in to read:** Entra sign-in for Azure Key Vault (IP, credential, uti), then AuditEvent with the same object ID and IP.
- **Grant to read:** ARM access policy or role change, then the first reads by that identity.
- **Read to use:** each secret read, then sign-ins or logins with that credential in its target: Entra service principal sign-ins, SQL logins, storage key use, API calls.
- **On-prem and apps:** apps or servers that hold the vault's client secret (web.config, pipelines) explain how the attacker got vault access (IIS doc).

## Blast radius

- **Confirmed:** secrets, keys and certificates proven read or used; access and settings proven changed.
- **Potential:** every secret the identity could read; every system those secrets unlock; anything signed or decrypted with the vault's keys; everything in vaults without AuditEvent logs.

## Containment

- **Rotate every secret read,** starting with service principal secrets, database passwords and storage keys; then check each target for misuse.
- **Remove the attacker's access:** delete added access policies and role assignments; disable the compromised identity.
- **Close the network:** default action Deny, private endpoints, remove added IPs.
- **Protect against destruction:** keep soft delete and turn on purge protection; recover deleted items within the retention window.
- **Certificates:** revoke and reissue exposed certificates.
- **Move to RBAC** from access policies so Contributor can't self-grant data access.
- **Logging:** turn on AuditEvent to Log Analytics and Defender for Key Vault.

## Field reference

### AuditEvent fields (`AzureDiagnostics` names; `AZKVAuditLogs` uses similar ones)

| Field | What it is | If you see this |
| --- | --- | --- |
| `TimeGenerated` | Operation time (UTC) | Bursts or off-hours reads |
| `OperationName` | SecretGet, SecretList, SecretSet, SecretDelete, KeySign, KeyDecrypt, CertificateGet, VaultGet | SecretList then many SecretGet |
| `ResultSignature`, `httpStatusCode_d` | Result | 403 bursts: identity probing without rights |
| `CallerIPAddress` | Source IP | Attacker or hosting IPs |
| `identity_claim_oid_g` | Caller object ID | Compromised or unknown identities |
| `identity_claim_appid_g` | Caller app ID | Unusual apps, CLI or PowerShell for app-only identities |
| `identity_claim_upn_s` | User (if any) | Users reading secrets they never use |
| `id_s` / `requestUri_s` | Secret, key or certificate and version | Which items to rotate |
| `clientInfo_s` | Client and SDK | Tools versus apps |
| `isAccessPolicyMatch_b`, `isRbacAuthorized_b` | Which model allowed it | Access through a policy the attacker added |

### ARM operations to watch

| Operation | Meaning |
| --- | --- |
| `Microsoft.KeyVault/vaults/write` | Vault settings: network, soft delete, purge protection, access model |
| `Microsoft.KeyVault/vaults/accessPolicies/write` | Access policy added, changed or removed |
| `Microsoft.KeyVault/vaults/delete`, `locations/deletedVaults/purge/action` | Vault deleted or purged |
| `Microsoft.Authorization/roleAssignments/write` | Key Vault data roles granted |
| `Microsoft.Insights/diagnosticSettings/write`, `delete` | Logging changed |

## Research further

```kusto
// Secret harvesting by identity and IP
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT" and OperationName in ("SecretGet", "SecretList")
| summarize Reads = count(), Secrets = dcount(id_s), First = min(TimeGenerated), Last = max(TimeGenerated)
  by identity_claim_oid_g, CallerIPAddress, Resource
| order by Secrets desc
```
