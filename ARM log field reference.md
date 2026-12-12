# ARM log field reference

Dec 12, 2026 · @joe

## How to use this reference

Each section lists the fields that matter in an investigation. For every field: what it is, what normal looks like, what unusual values mean, and where to pivot next. Field names differ by source, so the first column gives the main spellings:

- **ADX / internal tables** (EventServiceEntries, HTTP incoming requests): `TIMESTAMP`, `principalOid`, `clientIpAddress`, `resourceUri`, `correlationId`
- **Log Analytics `AzureActivity`:** `TimeGenerated`, `Caller`, `CallerIpAddress`, `_ResourceId`, `CorrelationId`
- **Activity Log JSON (portal or export):** `eventTimestamp`, `caller`, `httpRequest.clientIpAddress`, `resourceId`, `correlationId`

Match capitals to your own `take 10` output.

## Identity fields and token claims

The caller's token claims ride along with each ARM event (`Claims` in AzureActivity, `claims` in JSON, separate columns in some internal tables).

| Field | What it is | Expected values | If you see this | Pivot to |
| --- | --- | --- | --- | --- |
| `principalOid` / `Caller` / claim `oid` | Object ID of the identity that made the call | A user's UPN or object ID; a service principal or managed identity object ID (GUID) | A GUID you can't match to a known app; a user UPN on automation-only resources | Entra: service principal or user by object ID |
| claim `appid` (v1) / `azp` (v2) | Client app that requested the token | Azure Portal, Azure CLI, Azure PowerShell, or the app's own ID for service principals | CLI or PowerShell for a user who only uses the portal; an unknown third-party app ID | Entra sign-ins by app ID |
| claim `idtyp` | Identity type | `app` for service principals and managed identities, `user` for users | `app` where you expected a person, or the reverse | Which sign-in table to search |
| claim `appidacr` (v1) / `azpacr` (v2) | How the client authenticated | 0 = public client (user via CLI or portal), 1 = client secret, 2 = certificate or client assertion | 1 on an app that should only use certificates; changes over time for the same app | Entra service principal sign-in credential type and key ID |
| claim `tid` | Tenant that issued the token | The customer's tenant ID | A foreign tenant: guest, multi-tenant app or Lighthouse | Cross-tenant access, guest accounts |
| claim `uti` | Unique token ID | One per token, shared by every call made with it | Same `uti` from different IPs means the token was copied | Entra sign-in `uniqueTokenIdentifier` (exact match) |
| claim `ipaddr` | IP the token was issued to | Same as the caller IP | Token issued to one IP, used from another: replay or proxy | Entra sign-in IP |
| claim `xms_mirid` | Managed identity's resource ID | Present only for managed identities; names the VM or app owning it | Present means the call came from code on that resource | That resource's logs (VM, app) |
| claim `aud` | Token audience | `https://management.azure.com/` or `https://management.core.windows.net/` | Anything else is not an ARM token | — |
| claim `amr` | How the user authenticated | `pwd`, `mfa`, `rsa`, `wia` | No `mfa` on an admin action | Entra sign-in MFA details |
| claim `wids` | Entra role template IDs the user holds | Present for admins | Unexpected admin role IDs | Entra role assignments |
| claim `name`, `upn`, `unique_name` | Display name and UPN | Users only | — | Entra user |

## Request and result fields

| Field | What it is | Expected values | If you see this | Pivot to |
| --- | --- | --- | --- | --- |
| `operationName` / `OperationNameValue` | The ARM operation | `Provider/type/write`, `/delete`, `/action`, `/read` | `listKeys/action`, `publishxml/action`, `runCommand/action`, `roleAssignments/write` | ARM investigation doc, risky operations |
| `httpMethod` | HTTP verb | GET (read), PUT or PATCH (write), DELETE, POST (action) | Bursts of GET from a new caller: recon; POST on list operations: credential access | HTTP incoming table for reads |
| `status` / `ActivityStatusValue` | Outcome stage | Started, Accepted, Succeeded, Failed, Canceled | Failed in bulk: probing or missing permission | `subStatus` |
| `subStatus` / `ActivitySubstatusValue` / `properties.statusCode` | HTTP result | OK, Created, Accepted, NoContent | Forbidden (403): the caller tried something its role doesn't allow, typical of recon or escalation attempts; Conflict: resource state clash | Role assignments for that caller |
| `eventName` | Event phase | BeginRequest and EndRequest per write | Counting both doubles your numbers | Filter to EndRequest or one status |
| `level` | Severity | Informational, Warning | Error or Critical on many operations | Failed operations |
| `category` / `CategoryValue` | Activity Log category | Administrative for almost everything you hunt | Security (Defender alerts), Policy (deny or audit), ServiceHealth | Defender alerts, policy compliance |
| `TIMESTAMP` / `TimeGenerated` / `eventTimestamp` | When the event happened (UTC) | — | Activity outside the identity's normal hours | Timeline across logs; allow a few minutes of ingestion lag |
| `submissionTimestamp` | When it was logged | Seconds to minutes after the event | — | Use event time for timelines |

## Resource fields

| Field | What it is | Expected values | If you see this | Pivot to |
| --- | --- | --- | --- | --- |
| `resourceUri` / `_ResourceId` / `resourceId` | Full path of the target | `/subscriptions/{sub}/resourceGroups/{rg}/providers/{provider}/{type}/{name}[/{childType}/{childName}]` | Resources outside the caller's usual subscription or group | Resource Graph for current state |
| `subscriptionId` | Subscription | Known customer subscriptions | A subscription nobody mentioned | Role assignments at that scope |
| `ResourceGroup` | Resource group (derived from the URI) | Known groups | Many groups from one caller in a short time | Resources and Subscriptions page |
| `resourceProvider` / `ResourceProviderValue` | Service namespace | Microsoft.Compute, Microsoft.Web, Microsoft.Storage | Microsoft.HybridCompute (on-prem via Arc), Microsoft.Automation, Microsoft.Authorization | That service's own logs |
| Resource type (derived) | Provider plus type | `Microsoft.Compute/virtualMachines` | Child types such as `/extensions/`, `/runCommands/` | Common resource types table, ARM investigation doc |
| `ResourceName` (derived) | Last name segment | VM, app or account name | Random-looking names on extensions or deployments | Check provider and type, not the name |
| `authorization.scope` | Scope the permission was checked at | Usually the resource itself | — | `authorization.evidence` below |

## Correlation fields

| Field | What it is | Expected values | If you see this | Pivot to |
| --- | --- | --- | --- | --- |
| `correlationId` | Groups all events of one request, including Begin and End and any child operations | One GUID per user action; a template deployment shares it across every resource it creates | One correlationId across dozens of resources: a deployment or script doing many things at once | All events with that correlationId |
| `operationId` | ID of one operation within the request | Shared by its Begin and End events | — | Pair Begin with End |
| `eventDataId` | Unique ID of this single event row | Unique per row | Use for de-duplication | — |
| `httpRequest.clientRequestId` | ID the client sent (x-ms-client-request-id) | Set by CLI, SDKs and portal | The same value across retries; tools sometimes set fixed or patterned values | HTTP incoming table, client tooling |
| `properties.serviceRequestId` / activity ID | ID from the backing service | Varies by provider | — | Provider support cases, service logs |
| claim `uti` | Token ID (see identity) | — | The strongest link to Entra | Entra `uniqueTokenIdentifier` |

Rule of thumb: `uti` ties ARM to the sign-in, `correlationId` ties ARM events to each other.

## Context, authorization and body fields

| Field | What it is | Expected values | If you see this | Pivot to |
| --- | --- | --- | --- | --- |
| `clientIpAddress` / `CallerIpAddress` | Source IP of the call | Corporate egress, Azure IPs for automation | Hosting, VPN or residential IPs; many countries for one identity | Entra sign-ins, flow logs, threat intel |
| `userAgent` (HTTP incoming table) | Client software | `AzureCLI/2.x`, `azsdk-python-*`, PowerShell, Terraform, browser strings for the portal | `python-requests`, `curl`, Go HTTP client, empty or odd strings: custom tooling | Other calls with the same agent |
| `authorization.action` | The permission checked | Matches the operation name | — | — |
| `authorization.evidence.role` | Role that allowed the call | Contributor, Owner, specific built-in roles | A broad role on a narrow-job identity | Role assignment below |
| `authorization.evidence.roleAssignmentId` and `roleAssignmentScope` | The exact assignment that granted access, and its scope | An assignment at the resource or group | Scope at subscription or management group: inherited, wider blast radius | Role assignment history for that ID |
| `authorization.evidence.principalType` | What held the assignment | User, ServicePrincipal, Group | Group: access came through membership | Group membership in Entra audit |
| `properties.requestbody` | What the caller sent | Present for some writes | Role assignment body shows who got which role; NSG rule body shows port and source | Parse with `parse_json` |
| `properties.responseBody` | What came back | Often empty | — | — |
| `properties.message`, `entity`, `hierarchy` | Human-readable summary, target and management group path | — | `hierarchy` shows which management groups sit above the resource | Inherited role scopes |

## Your internal tables

| Table | Holds | Use it for |
| --- | --- | --- |
| EventServiceEntries | Writes, deletes and actions, with Begin and End | Changes, credential access, persistence, impact |
| HTTP incoming requests | Every HTTP call, including GET reads, with user agent | Recon, enumeration, tooling fingerprint |

Customers only see the Activity Log, which matches EventServiceEntries. Reads exist only in the HTTP incoming table.

## Gotchas

- **Double counting:** writes log Begin and End (and often Started, Accepted, Succeeded). Pick one status or EndRequest before counting.
- **No reads in the Activity Log:** absence of a read is not proof nothing was read.
- **Caller isn't always a name:** service principals and managed identities show as GUIDs. Resolve them in Entra.
- **Names lie:** extension, deployment and run command names are labels. Use provider and type.
- **Request bodies are patchy:** many writes log no body, so "what changed" needs Change Analysis or Resource Graph `resourcechanges`.
- **Time zones:** all timestamps are UTC.
- **Casing varies:** match operation names with `has` or `=~`, not `==`.

## Research further

These fields get you to the right rows. Go deeper with KQL against your tables:

```kusto
// Everything one token did
_arm_requests | where uti == "<uti>" | order by TIMESTAMP asc

// Which role assignment let the caller in
AzureActivity
| where Caller == "<objectId>"
| extend Auth = parse_json(Authorization)
| summarize by tostring(Auth.evidence.role), tostring(Auth.evidence.roleAssignmentScope)

// All events of one request
_arm_requests | where correlationId == "<correlationId>"
```

Then move to the ARM investigation doc for what each finding means for blast radius and containment.
