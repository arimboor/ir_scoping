# Microsoft Graph activity log investigations

Dec 12, 2026 · @joe

## What Graph activity logs are

A record of every HTTP request made to Microsoft Graph in the tenant: by users, apps acting for users (delegated), and apps acting as themselves (application). Table `MicrosoftGraphActivityLogs`, sent through Entra diagnostic settings to Log Analytics, storage or Event Hub. Needs Entra ID P1 or P2, is off by default, and records only from the moment the setting is created (see the log enablement guide).

## What they show

- **Every API call:** method, full request URI, response status, size and duration
- **Who:** user object ID, service principal ID, app ID, token type
- **From where:** IP address, user agent, location
- **Which token:** `SignInActivityId` matching the Entra sign-in's unique token identifier
- **Reads as well as writes,** so enumeration and data access are visible

## What they can't see

- **Calls made before the diagnostic setting existed.**
- **Request and response bodies:** you see `/users/{id}/messages`, not the mail content or what a PATCH changed (use Entra audit and UAL for changes).
- **Other APIs:** Exchange EWS and REST, SharePoint REST, Azure AD Graph (legacy), ARM and Key Vault are logged elsewhere or not at all.
- **Some Graph workloads** may be partly covered; check for gaps against UAL.

## What you can assume

- **High-volume GET on `/users`, `/groups`, `/servicePrincipals`, `/applications`, `/directoryRoles` from one identity** is directory enumeration (ROADtools, AzureHound, GraphRunner style).
- **Mail or file endpoints called by an app with no user context** means application permissions are in use; check consent.
- **Writes to `/applications/{id}/addPassword`, `/servicePrincipals/{id}/appRoleAssignments` or `/roleManagement`** are persistence or escalation attempts.
- **The same `SignInActivityId` from two IPs** means a stolen token.
- **No Graph logs for the window** means you can only infer Graph use from sign-ins with resource Microsoft Graph.

## Attack patterns and evidence

| Pattern | Requests to look for |
| --- | --- |
| Directory enumeration | Bursts of GET `/users`, `/groups`, `/groups/{id}/members`, `/servicePrincipals`, `/applications`, `/directoryRoles`, `/roleManagement/directory/roleAssignments`, `/organization`, `/domains`; paging (`$skiptoken`) through everything |
| Mail access | GET `/users/{id}/messages`, `/mailFolders/{id}/messages`, `/messages/{id}/$value`, attachments; `/search/query` for keywords |
| Mail sending | POST `/users/{id}/sendMail` from unusual apps or IPs |
| Mailbox rules | POST or PATCH `/users/{id}/mailFolders/inbox/messageRules` |
| File access | GET `/drives/{id}/root/children`, `/drives/{id}/items/{id}/content`, `/sites/{id}/drives`; `/search/query` on driveItems |
| Teams and chat access | GET `/chats`, `/chats/{id}/messages`, `/teams/{id}/channels/{id}/messages` |
| App persistence | POST `/applications/{id}/addPassword`, `/addKey`, `/federatedIdentityCredentials`; `/servicePrincipals/{id}/addPassword` |
| Privilege escalation | POST `/servicePrincipals/{id}/appRoleAssignments` (granting itself app roles), `/roleManagement/directory/roleAssignments`, `/directoryRoles/{id}/members/$ref`, `/groups/{id}/members/$ref` on privileged groups |
| Consent and permissions | POST `/oauth2PermissionGrants` |
| Policy tampering | PATCH or DELETE `/identity/conditionalAccess/policies/{id}`, `/policies/authenticationMethodsPolicy` |
| User takeover | PATCH `/users/{id}` (password profile), POST `/users/{id}/authentication/methods` (adding MFA methods) |
| Device code and token abuse tooling | Typical user agents of offensive tools, or empty or generic agents (python-requests, Go) with high volume |

## Correlation

- **Token to sign-in:** `SignInActivityId` equals the Entra sign-in `UniqueTokenIdentifier`; that gives you the credential, MFA and IP behind every call (Entra field reference).
- **Reads to changes:** Graph writes line up with Entra audit entries (credentials added, roles granted) and UAL entries (mail rules, sends, file actions); Graph shows the API call, audit and UAL show the result.
- **App to consent:** an app ID making mail or file calls should have a consent or app role assignment in Entra audit.
- **IP to other logs:** Graph caller IPs searched in sign-ins, ARM and UAL show the same actor across planes.
- **On-prem and endpoint:** user agents and IPs tie back to hosts where tooling ran (Windows 11 investigations); synced accounts tie to AD (hybrid doc).

## Blast radius

### Confirmed impact

- Objects proven read: users, groups, mail, files, chats
- Writes proven made: credentials, roles, rules, policies
- Identities and apps proven used

### Potential exposure

- Everything the token's permissions allowed during its lifetime
- For application permissions, tenant-wide data in those scopes
- Activity before the logs were enabled, which can't be ruled out

## Containment

- **Compromised user or app** → revoke sessions, remove the credential, disable the service principal (Entra investigation doc).
- **Dangerous permissions** → remove app role assignments and consent grants; review apps holding Mail.Read, Files.Read.All, RoleManagement.ReadWrite.Directory or Application.ReadWrite.All.
- **Persistence made through Graph** → remove added credentials, role assignments, rules and MFA methods (Entra audit and UAL docs).
- **Limit app reach** → use RBAC for Applications or application access policies to scope mail and file access.
- **Logging** → keep Graph activity logs on, with retention that covers your investigation window.

## Field reference (`MicrosoftGraphActivityLogs`)

| Field | What it is | Expected values | If you see this | Pivot to |
| --- | --- | --- | --- | --- |
| `TimeGenerated` | Request time (UTC) | — | Bursts or off-hours | Timeline |
| `RequestMethod` | HTTP verb | GET mostly | POST, PATCH, DELETE on apps, roles, policies | Entra audit |
| `RequestUri` | Full URL called | App-specific endpoints | Directory-wide listings, mail and file endpoints, `/addPassword` | Attack patterns above |
| `ResponseStatusCode` | Result | 200, 201, 204 | 403 bursts: permission probing; 429: throttled enumeration | — |
| `ResponseSizeBytes` | Bytes returned | Small | Large totals per identity: bulk reads | — |
| `DurationMs` | Request time | — | — | — |
| `UserId` | Signed-in user (delegated calls) | Known users | Empty means app-only access | Entra user |
| `ServicePrincipalId`, `AppId` | Calling app | Known apps | Unknown or newly created apps; Graph Explorer, Azure CLI or PowerShell from odd users | Consent, app registration |
| `IPAddress` | Source IP | Corporate and Azure IPs | Hosting, VPN, foreign IPs | Sign-ins, ARM, UAL |
| `UserAgent` | Client | SDKs and Microsoft clients | python-requests, Go, curl, offensive tool agents | Endpoint where tooling ran |
| `SignInActivityId` | Token ID | — | Same ID from different IPs: token theft | Entra `UniqueTokenIdentifier` |
| `TokenIssuedAt` | When the token was issued | Within the last hour or so | Old tokens still in use (CAE or long-lived) | Sign-in time |
| `Roles`, `Scopes` | Application roles or delegated scopes in the token | Least privilege | Broad scopes like Directory.ReadWrite.All, Mail.ReadWrite | App permissions |
| `ClientRequestId`, `RequestId` | Request IDs | — | — | Microsoft support |
| `Location` | Region served | — | — | — |

## Research further

```kusto
// What one identity did, grouped by endpoint
MicrosoftGraphActivityLogs
| where UserId == "<objectId>" or ServicePrincipalId == "<objectId>"
| extend Endpoint = tostring(split(tostring(parse_url(RequestUri).Path), "/")[2])
| summarize Calls = count(), Bytes = sum(ResponseSizeBytes), Methods = make_set(RequestMethod), IPs = make_set(IPAddress) by Endpoint
| order by Calls desc

// Directory enumeration
MicrosoftGraphActivityLogs
| where RequestMethod == "GET" and RequestUri has_any ("/users", "/groups", "/servicePrincipals", "/applications", "/directoryRoles")
| summarize Calls = count() by UserId, ServicePrincipalId, AppId, IPAddress, bin(TimeGenerated, 10m)
| where Calls > 200

// Tie Graph calls to sign-ins
MicrosoftGraphActivityLogs
| join kind=inner (union SigninLogs, AADNonInteractiveUserSignInLogs, AADServicePrincipalSignInLogs | project UniqueTokenIdentifier, SigninIP = IPAddress, ResultType)
    on $left.SignInActivityId == $right.UniqueTokenIdentifier
| where IPAddress != SigninIP
```
