# Entra Dashboard - Page 2 Failed Sign-ins and MFA

Dec 8, 2026 · @joe

Password attacks and MFA abuse. Needs `_entra_signins` from the setup document. The key tile is "Success after failures": it shows where a guessing attack worked. Thresholds (5 users, 10 failures, 3 denials) are starting points to tune.

## Failures by reason (Bar chart)

```kql
_entra_signins
| where not(Success)
| summarize Failures = count() by FailureReason
| order by Failures desc
```

## Password spray: one IP, many users (Table)

```kql
_entra_signins
| where ResultType in ("50126", "50053")
| summarize Users = dcount(UserId), Failures = count(), Country = take_any(Country),
            FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
  by IPAddress
| where Users >= 5
| order by Users desc
```

## Brute force: one user, many failures (Table)

```kql
_entra_signins
| where ResultType in ("50126", "50053")
| summarize Failures = count(), IPs = make_set(IPAddress, 20), Countries = make_set(Country, 10),
            FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
  by UserPrincipalName
| where Failures >= 10
| order by Failures desc
```

## MFA fatigue: repeated denials (Table)

```kql
_entra_signins
| where ResultType == "500121"
| summarize Denials = count(), IPs = make_set(IPAddress, 10)
  by UserPrincipalName, Hour = bin(TimeGenerated, 1h)
| where Denials >= 3
| order by Hour desc
```

## Success after failures (Table)

```kql
_entra_signins
| summarize Failed = countif(not(Success)),
            FirstFailure = minif(TimeGenerated, not(Success)),
            LastSuccess = maxif(TimeGenerated, Success),
            Reasons = make_set_if(FailureReason, not(Success), 10)
  by UserPrincipalName, IPAddress
| where Failed >= 5 and LastSuccess > FirstFailure
| order by Failed desc
```

## Single-factor successes (Table)

```kql
_entra_signins
| where Success and SignInType == "Interactive"
| where AuthenticationRequirement =~ "singleFactorAuthentication"
| summarize SignIns = count(), Apps = make_set(AppDisplayName, 10), Countries = make_set(Country, 10)
  by UserPrincipalName, IPAddress
| order by SignIns desc
```

Single factor is often by design, for example SAML apps where a third-party MFA such as Duo runs after Entra. Check those apps' own MFA logs before calling it a gap.

## Conditional Access blocks and legacy auth (Table)

```kql
_entra_signins
| where ResultType == "53003" or LegacyAuth
| project TimeGenerated, UserPrincipalName, IPAddress, Country, AppDisplayName,
          ClientAppUsed, ResultType, FailureReason, ConditionalAccessStatus
| order by TimeGenerated desc
```
