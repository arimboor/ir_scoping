# Entra Dashboard - Page 5 Tokens and Sessions

Dec 8, 2026 · @joe

Token theft and session replay. Needs `_entra_signins` (the token lookup also uses `_entra_service_principal_signins`) from the setup document. A stolen token shows up as one session, or one user's refreshes, coming from an IP or country that never did the interactive sign-in. To tie an ARM call to its sign-in, copy the `uti` claim from the ARM logs into the Token ID box.

## Sessions used from several IPs (Table)

```kql
_entra_signins
| where Success and isnotempty(SessionId)
| summarize IPs = make_set(IPAddress, 20), IPCount = dcount(IPAddress),
            Countries = make_set(Country, 10), CountryCount = dcount(Country),
            Agents = make_set(UserAgent, 5),
            Start = min(TimeGenerated), End = max(TimeGenerated)
  by UserPrincipalName, SessionId
| where IPCount > 1
| order by CountryCount desc, IPCount desc
```

## Token use from IPs with no interactive sign-in (Table)

```kql
let interactiveIPs = _entra_signins
    | where SignInType == "Interactive" and Success
    | distinct UserId, IPAddress;
_entra_signins
| where SignInType == "Non-interactive" and Success
| join kind=leftanti interactiveIPs on UserId, IPAddress
| summarize Refreshes = count(), Apps = make_set(AppDisplayName, 10),
            Country = take_any(Country), Agent = take_any(UserAgent),
            FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
  by UserPrincipalName, IPAddress
| order by Refreshes desc
```

This is the strongest token-replay signal on the dashboard. Corporate proxies and mobile networks cause noise, so compare the IP's owner and country with the user's normal ones.

## Token lookup (uti) (Table, fill the Token ID box)

```kql
union _entra_signins, _entra_service_principal_signins
| where isnotempty(_uti)
| project TimeGenerated, SignInType, UserPrincipalName, IPAddress, Country, AppDisplayName,
          ResourceDisplayName, AuthenticationRequirement, ConditionalAccessStatus,
          SessionId, UniqueTokenIdentifier, UserAgent
```

## Session trace (Table, fill the Session ID box)

```kql
_entra_signins
| where isnotempty(_sessionId)
| project TimeGenerated, SignInType, UserPrincipalName, IPAddress, Country, AppDisplayName,
          ResourceDisplayName, Success, FailureReason, UserAgent, UniqueTokenIdentifier
| order by TimeGenerated asc
```

## Long-lived sessions (Table)

```kql
_entra_signins
| where Success and isnotempty(SessionId)
| summarize Start = min(TimeGenerated), End = max(TimeGenerated), SignIns = count(),
            IPs = dcount(IPAddress)
  by UserPrincipalName, SessionId
| extend DurationHours = round((End - Start) / 1h, 1)
| where DurationHours > 24
| order by DurationHours desc
```
