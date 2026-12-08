# Entra Dashboard - Page 8 Token Flows and Session Artifacts

Dec 8, 2026 · @joe

How the token was obtained, not just whether the sign-in worked. Needs `_entra_signins` (the ASN tile also uses `_entra_service_principal_signins`) from the setup document. Covers device code phishing, password-only protocols, PRT abuse, KMSI, unbound tokens and phishing-proxy sessions, drawn from public community hunting queries.

## Device code flow sign-ins (Table)

```kql
_entra_signins
| where AuthenticationProtocol =~ "deviceCode" or OriginalTransferMethod =~ "deviceCodeFlow"
| project TimeGenerated, SignInType, UserPrincipalName, IPAddress, Country, AppDisplayName,
          ResourceDisplayName, IncomingTokenType, Success, SessionId, UserAgent
| order by TimeGenerated desc
```

Device code sign-ins are rare in most tenants. Device code followed by a PRT used from an unmanaged device is the chain several phishing kits use to register a device and keep access.

## PRT used from unmanaged devices (Table)

```kql
_entra_signins
| where Success and IncomingTokenType =~ "primaryRefreshToken" and IsManaged != true
| where ResourceDisplayName != "Device Registration Service"
| project TimeGenerated, UserPrincipalName, IPAddress, Country, DeviceName, DeviceId, TrustType,
          OriginalTransferMethod, ResourceDisplayName, UserAgent
| order by TimeGenerated desc
```

## Password-only protocols: ROPC and legacy (Table)

```kql
_entra_signins
| where AuthenticationProtocol =~ "ropc" or LegacyAuth
| summarize SignIns = count(), Succeeded = countif(Success), IPs = make_set(IPAddress, 20),
            Apps = make_set(AppDisplayName, 10), LastSeen = max(TimeGenerated)
  by UserPrincipalName, AuthenticationProtocol, ClientAppUsed
| order by Succeeded desc
```

## KMSI then success (Table)

```kql
_entra_signins
| where SignInType == "Interactive"
| summarize KmsiPrompts = countif(KmsiInterrupt),
            FirstKmsi = minif(TimeGenerated, KmsiInterrupt),
            Successes = countif(Success),
            Agents = make_set(UserAgent, 5), Countries = make_set(Country, 5)
  by UserPrincipalName, IPAddress, SessionId
| where KmsiPrompts > 0 and Successes > 0
| order by FirstKmsi desc
```

Error 50140 is the "Keep me signed in" prompt. Accepting it gives a long-lived session cookie, which is what a phishing proxy wants to capture. KMSI from an IP, ASN or user agent the user doesn't normally use deserves a closer look.

## One session, several user agents (Table)

```kql
_entra_signins
| where Success and isnotempty(SessionId)
| summarize Agents = make_set(UserAgent, 10), AgentCount = dcount(UserAgent),
            IPs = make_set(IPAddress, 10), ASNs = make_set(ASN, 10),
            Start = min(TimeGenerated), End = max(TimeGenerated)
  by UserPrincipalName, SessionId
| where AgentCount > 1
| order by AgentCount desc
```

A user agent change mid-session is typical of phishing proxies such as Evilginx, where the proxy signs in and the stolen cookie is replayed from a different client.

## Unbound tokens and CAE (Table)

```kql
_entra_signins
| where Success
| summarize SignIns = count(), Unbound = countif(TokenProtection =~ "unbound"),
            Bound = countif(TokenProtection =~ "bound"), CaeTokens = countif(IsCaeToken)
  by UserPrincipalName, AppDisplayName
| order by Unbound desc
```

Bound tokens are tied to the device and can't be replayed elsewhere. CAE tokens can be revoked quickly after a password reset or session revoke. Unbound, non-CAE tokens stay usable after containment.

## Network spread by ASN (Table)

```kql
union _entra_signins, _entra_service_principal_signins
| where Success and isnotempty(ASN)
| summarize SignIns = count(), Identities = dcount(UserId), IPs = dcount(IPAddress),
            Countries = make_set(Country, 10), FirstSeen = min(TimeGenerated)
  by ASN
| order by Identities asc, SignIns desc
```

## Guests and cross-tenant sign-ins (Table)

```kql
_entra_signins
| where UserType =~ "Guest" or CrossTenantAccessType !in~ ("none", "")
| summarize SignIns = count(), Apps = make_set(AppDisplayName, 10), IPs = make_set(IPAddress, 10),
            LastSeen = max(TimeGenerated)
  by UserPrincipalName, UserType, CrossTenantAccessType, HomeTenantId
| order by SignIns desc
```
