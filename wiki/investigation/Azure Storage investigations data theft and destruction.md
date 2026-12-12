# Azure Storage investigations: data theft and destruction

Dec 12, 2026 · @joe

## How storage is accessed

| Method | Identity in logs? | Typical abuse |
| --- | --- | --- |
| Entra ID (OAuth) | Yes: object ID and app ID | Stolen user or service principal token with a data role (Storage Blob Data Reader, Contributor, Owner) |
| Account key (Shared Key) | No | Key pulled with ARM listKeys, or found in config, code or connection strings |
| Account SAS | No (signed with a key) | Created with listAccountSas or locally from a stolen key; broad and long-lived |
| Service SAS and stored access policy | No | Shared URLs that leak; long expiry |
| User delegation SAS | Partly (the delegating identity) | Created by a compromised identity |
| Anonymous public access | No | Container set to public read |

The main point for investigations: key and SAS access carries no identity, so you tie it back through IP, user agent, time and the ARM call that exposed the key.

## Evidence sources

| Source | What it shows | Notes |
| --- | --- | --- |
| ARM Activity Log | listKeys, regenerateKey, listAccountSas, listServiceSas, account writes (public access, network rules, shared key allowed), deletes | On by default, 90 days |
| Storage resource logs (`StorageBlobLogs`, `StorageFileLogs`, `StorageQueueLogs`, `StorageTableLogs`) | Every data operation: time, operation, auth type, caller IP, object, bytes, status | Off by default; set per service (blob, file, queue, table) |
| Metrics | Transactions, egress and ingress per account and API | On by default, 93 days; shows bulk reads even without logs |
| Defender for Storage | Alerts for unusual access, anonymous access, malware uploads, data exfiltration patterns | If the plan is on |
| Entra sign-ins | Tokens issued for the Azure Storage resource | Only for OAuth access |
| Blob versioning, soft delete, change feed | Prior versions and a record of blob changes | Only if turned on |

## What these logs show and miss

- **Show:** who exposed keys and changed settings (ARM); every read, write, list and delete with IP and auth type (resource logs); volume over time (metrics).
- **Miss:** who used a key or SAS; any data access if resource logs were off (metrics only give totals); access via AzCopy or SDK looks the same as an app's.

## What you can assume

- **listKeys by an unexpected caller** means the account's data is exposed until the keys are rotated.
- **AuthenticationType AccountKey or SAS from an attacker IP** proves data access with a stolen key.
- **Many GetBlob or ListBlobs operations, or an egress spike,** is bulk download until explained.
- **Public access or network rules opened just before reads** is the attacker making the data reachable.
- **Soft delete or versioning turned off, then deletes** is destruction, not mistakes.

## Attack paths and evidence

| Attack | What it is | Evidence to look for |
| --- | --- | --- |
| Key theft through ARM | Identity with Contributor or Storage Account Contributor lists keys | `Microsoft.Storage/storageAccounts/listKeys/action` from unusual callers or IPs, often across many accounts in minutes |
| Leaked keys or connection strings | Keys found in app settings, web.config, code, pipelines | AccountKey operations from new IPs with no matching listKeys; check app config exposure (IIS, App Service docs) |
| SAS creation | Long-lived account SAS made for persistent access | `listAccountSas/action` or `listServiceSas/action` in ARM; SAS operations from attacker IPs in resource logs |
| OAuth data access | Stolen token with a data-plane role | Entra sign-ins for Azure Storage; resource logs with RequesterObjectId of the compromised identity |
| Bulk download (exfiltration) | Copy containers or shares out | Bursts of GetBlob, ListBlobs, GetFile; egress spikes in metrics; user agents like AzCopy, azsdk or rclone |
| Making data reachable | Turn on public access, open network rules, allow shared key | `storageAccounts/write` changing allowBlobPublicAccess, publicNetworkAccess, networkAcls, allowSharedKeyAccess; container ACL set to Blob or Container |
| Destruction and cloud ransomware | Delete or overwrite data, disable recovery | Soft delete, versioning or point-in-time restore turned off (`blobServices/write`); lifecycle rules set to delete (`managementPolicies/write`); mass DeleteBlob or PutBlob overwrites; account delete |
| Customer-managed key abuse | Encryption key in Key Vault removed or replaced to lock out the owner | Key Vault key deletion or access policy changes; storage encryption settings changed |
| Malicious hosting | Upload phishing pages or malware to public blobs or static websites | PutBlob of .html or executables; static website enabled; Defender malware alerts |
| Disk and backup data | Disk snapshot exported through a SAS (`beginGetAccess`) | ARM compute events (ARM investigation doc); storage reads of the exported VHD |

## Correlation

- **ARM to data plane:** listKeys (caller, IP, time) in ARM, then AccountKey operations in resource logs from the same or related IPs.
- **Entra to data plane:** a sign-in for Azure Storage (uti, IP), then resource log entries with that RequesterObjectId and IP.
- **Metrics to logs:** egress spikes narrow the window when resource logs are huge or missing.
- **On-prem and endpoint:** connection strings found on servers or developer machines explain key leaks; AzCopy or rclone in execution artifacts on a host shows where the download ran (Windows 11 and server docs).
- **AI and search:** storage accounts used as AI Search data sources or Foundry storage expose indexed or training data (Azure AI doc).

## Blast radius

### Confirmed impact

- Keys and SAS proven listed or created
- Blobs, files, queues or tables proven read, written or deleted (resource logs)
- Settings proven changed (public access, network, recovery features)

### Potential exposure

- Every container, share, queue and table in an account whose key was exposed, for the whole time until rotation
- Everything a leaked SAS covers until it expires or its key is rotated
- Data with no resource logs, where access can't be ruled out (use metrics to bound it)
- Systems that trust data in the account (apps, pipelines, AI indexes) if it was altered

## Containment: if you see this, do this

- **Keys exposed** → rotate key1 and key2 (one at a time if apps depend on them); this also kills SAS signed with them. Then move apps to Entra auth and set `allowSharedKeyAccess` to false.
- **User delegation SAS abused** → revoke user delegation keys (`az storage account revoke-delegation-keys`).
- **Public access or network opened** → turn off public blob access, restore network rules, use private endpoints.
- **Destruction** → re-enable soft delete, versioning and point-in-time restore first; restore from soft delete, versions or backups; add a resource lock and immutability policies on critical containers.
- **Compromised identity** → remove its data roles and follow the Entra and ARM containment sections.
- **Malicious content** → remove uploaded files, disable static website if unused.
- **Logging** → turn on resource logs for blob, file, queue and table; turn on Defender for Storage.

### Order

1. Preserve evidence: export ARM, resource logs and metrics.
2. Cut access: rotate keys, revoke delegation keys, remove roles, close network access.
3. Protect data: re-enable recovery features before anything else is deleted.
4. Scope data for notification.
5. Watch: alerts on listKeys, egress spikes, setting changes and mass deletes.

## Field reference

### Resource log fields (`StorageBlobLogs` and siblings)

| Field | What it is | Expected values | If you see this |
| --- | --- | --- | --- |
| `TimeGenerated` | Request time (UTC) | — | Activity outside normal hours |
| `OperationName` | Data operation | GetBlob, PutBlob, ListBlobs, DeleteBlob, GetFile, ListContainers, SetBlobTier | Bursts of GetBlob or ListBlobs; mass DeleteBlob |
| `AuthenticationType` | How the caller authenticated | OAuth, AccountKey, SAS, Anonymous | AccountKey or SAS from new IPs; Anonymous on private data |
| `CallerIpAddress` | Source IP and port | App and corporate IPs | Attacker or hosting IPs |
| `RequesterObjectId`, `RequesterAppId`, `RequesterUpn` | Identity for OAuth calls | Known apps and users | Compromised identity or unknown app |
| `UserAgentHeader` | Client | App SDKs, Azure portal | AzCopy, azsdk-python, rclone, curl from new sources |
| `Uri`, `ObjectKey` | Object accessed | — | Sensitive containers |
| `StatusCode`, `StatusText` | Result | 200, 201, 206 | 403 bursts: probing with the wrong key or SAS |
| `ResponseBodySize`, `RequestBodySize` | Bytes out and in | Small and steady | Large totals per IP: exfiltration or upload |
| `AuthenticationHash` | Hash of the key or SAS used | — | Groups requests by the same SAS or key across IPs |
| `CorrelationId` | Request ID | — | Microsoft support cases |

### ARM operations to watch

| Operation | Meaning |
| --- | --- |
| `Microsoft.Storage/storageAccounts/listKeys/action` | Account keys read |
| `Microsoft.Storage/storageAccounts/regenerateKey/action` | Key rotated |
| `Microsoft.Storage/storageAccounts/listAccountSas/action`, `listServiceSas/action` | SAS created through ARM |
| `Microsoft.Storage/storageAccounts/write` | Account settings: public access, network, shared key, encryption |
| `Microsoft.Storage/storageAccounts/blobServices/write` | Soft delete, versioning, change feed settings |
| `Microsoft.Storage/storageAccounts/managementPolicies/write` | Lifecycle rules (can delete data) |
| `Microsoft.Storage/storageAccounts/blobServices/containers/write` | Container created or public access changed |
| `Microsoft.Storage/storageAccounts/delete` | Account deleted |

### Metrics to chart

- `Egress`, `Ingress`, `Transactions` (split by API name, authentication type and response type)

## Research further

```kusto
// Key-based access by IP with volume
StorageBlobLogs
| where AuthenticationType in ("AccountKey", "SAS")
| summarize Ops = count(), Bytes = sum(ResponseBodySize), Operations = make_set(OperationName), First = min(TimeGenerated), Last = max(TimeGenerated)
  by CallerIpAddress = tostring(split(CallerIpAddress, ":")[0]), AuthenticationHash, AccountName
| order by Bytes desc

// ARM key and SAS exposure on your dashboard tables
_arm_requests
| where operationName has_any ("storageAccounts/listKeys", "listAccountSas", "listServiceSas", "regenerateKey")
| project TIMESTAMP, operationName, ResourceName, principalOid, clientIpAddress
| order by TIMESTAMP asc
```
