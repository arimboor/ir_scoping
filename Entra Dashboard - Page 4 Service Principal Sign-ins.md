# Entra Dashboard - Page 4 Service Principal Sign-ins

Dec 8, 2026 · @joe

Apps signing in as themselves. Needs `_entra_service_principal_signins` from the setup document. Service principals normally run from a small, steady set of IPs, so a new IP, country or credential is the signal.

## Service principal sign-ins over time (Time chart)

```kql
_entra_service_principal_signins
| extend Result = iff(Success, "Success", "Failure")
| summarize SignIns = count() by bin(TimeGenerated, 1h), Result
```

## Service principals by IP spread (Table)

```kql
_entra_service_principal_signins
| summarize SignIns = count(), Failed = countif(not(Success)),
            IPs = dcount(IPAddress), Countries = make_set(Country, 10),
            Resources = make_set(ResourceDisplayName, 10),
            FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
  by ServicePrincipalName, AppId
| order by IPs desc
```

## New IPs in the second half of the window (Table)

```kql
let mid = _startTime + (_endTime - _startTime) / 2;
_entra_service_principal_signins
| where Success
| summarize FirstSeen = min(TimeGenerated), SignIns = count(), Country = take_any(Country)
  by ServicePrincipalName, AppId, IPAddress
| where FirstSeen >= mid
| order by FirstSeen desc
```

## Which credential was used (Table)

```kql
_entra_service_principal_signins
| where isnotempty(CredentialKeyId)
| summarize SignIns = count(), IPs = make_set(IPAddress, 20),
            FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
  by ServicePrincipalName, AppId, CredentialKeyId, ClientCredentialType
| order by ServicePrincipalName asc, FirstSeen asc
```

A key ID that appears for the first time mid-incident often means the actor added their own secret or certificate. Match it against the app's credentials in Entra and the audit log entry that added it.

## Failed service principal sign-ins (Table)

```kql
_entra_service_principal_signins
| where not(Success)
| summarize Failures = count(), Reasons = make_set(FailureReason, 10), IPs = make_set(IPAddress, 20),
            LastSeen = max(TimeGenerated)
  by ServicePrincipalName, AppId
| order by Failures desc
```
