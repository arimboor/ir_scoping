# Entra Dashboard - Page 1 Overview

Dec 8, 2026 · @joe

The shape of the sign-in activity on one screen. Needs both base queries, `_entra_signins` and `_entra_service_principal_signins`, from the setup document. Top tables sort by risky and failed activity first.

## Headline numbers (Multi stat, or Table)

```kql
union _entra_signins, _entra_service_principal_signins
| summarize
    ["Sign-ins"]          = count(),
    ["Successful"]        = countif(Success),
    ["Failed"]            = countif(not(Success)),
    ["Users or apps"]     = dcount(UserId),
    ["IPs"]               = dcount(IPAddress),
    ["Countries"]         = dcount(Country),
    ["Risky"]             = countif(IsRisky),
    ["Suspicious agents"] = countif(SuspiciousAgent)
| evaluate narrow()
| project Metric = Column, Value = toint(Value)
```

## Sign-ins over time (Time chart)

```kql
union _entra_signins, _entra_service_principal_signins
| extend Result = iff(Success, "Success", "Failure")
| summarize SignIns = count() by bin(TimeGenerated, 1h), Result, SignInType
| extend Series = strcat(SignInType, " - ", Result)
| project TimeGenerated, Series, SignIns
```

## Top 15 users (Table)

```kql
_entra_signins
| summarize SignIns = count(), Failed = countif(not(Success)), Risky = countif(IsRisky),
            IPs = dcount(IPAddress), Countries = make_set(Country, 10)
  by UserPrincipalName
| order by Risky desc, Failed desc
| take 15
```

## Top 15 IP addresses (Table)

```kql
union _entra_signins, _entra_service_principal_signins
| summarize SignIns = count(), Failed = countif(not(Success)), Risky = countif(IsRisky),
            Identities = dcount(UserId), Country = take_any(Country),
            FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
  by IPAddress
| order by Risky desc, Identities desc
| take 15
```

## Top 15 apps (Table)

```kql
union _entra_signins, _entra_service_principal_signins
| summarize SignIns = count(), Failed = countif(not(Success)), Identities = dcount(UserId)
  by AppDisplayName, AppId, SignInType
| order by SignIns desc
| take 15
```
