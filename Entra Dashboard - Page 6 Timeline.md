# Entra Dashboard - Page 6 Timeline

Dec 8, 2026 · @joe

Everything for the user, IP or app in the filter bar, oldest first, so it reads like a story. Needs both base queries from the setup document. Set the User or IP box first; without a filter this page is large. Export the full log to CSV from the tile's three-dot menu for the report.

## Activity over time by flag (Time chart)

```kql
union _entra_signins, _entra_service_principal_signins
| extend Stage = case(
    IsRisky,                         "Risky",
    SuspiciousAgent,                 "Suspicious agent",
    not(Success),                    "Failed",
    SignInType == "Interactive",     "Interactive success",
    SignInType == "Non-interactive", "Token refresh",
    "Service principal")
| summarize SignIns = count() by bin(TimeGenerated, 1h), Stage
```

## Visits by identity and IP (Table)

A gap of more than 30 minutes starts a new visit; change `30m` to suit.

```kql
union _entra_signins, _entra_service_principal_signins
| order by UserId asc, IPAddress asc, TimeGenerated asc
| extend NewVisit = iff(UserId != prev(UserId) or IPAddress != prev(IPAddress)
                        or TimeGenerated - prev(TimeGenerated) > 30m, 1, 0)
| extend VisitId = row_cumsum(NewVisit)
| summarize Start = min(TimeGenerated), End = max(TimeGenerated), SignIns = count(),
            Failed = countif(not(Success)), Apps = make_set(AppDisplayName, 10),
            Country = take_any(Country), Agent = take_any(UserAgent)
  by VisitId, UserPrincipalName, IPAddress, SignInType
| project-away VisitId
| order by Start asc
```

## Full log (Table)

```kql
union _entra_signins, _entra_service_principal_signins
| project TimeGenerated, SignInType, UserPrincipalName, IPAddress, Country, City,
          AppDisplayName, ResourceDisplayName, Success, FailureReason,
          AuthenticationRequirement, ConditionalAccessStatus, RiskLevelDuringSignIn,
          OS, Browser, UserAgent, SessionId, UniqueTokenIdentifier, CorrelationId
| order by TimeGenerated asc
```
