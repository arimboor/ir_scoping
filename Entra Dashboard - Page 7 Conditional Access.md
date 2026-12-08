# Entra Dashboard - Page 7 Conditional Access

Dec 8, 2026 · @joe

Which policies fired, which were only in report mode, and which sign-ins got through with no policy at all. Needs `_entra_signins` from the setup document. The "no policy applied" tile shows the gaps an attacker used; report-only results show what a policy would have blocked if it had been on.

## Policy results (Table)

```kql
_entra_signins
| mv-expand Policy = ConditionalAccessPolicies
| extend PolicyName = tostring(Policy.displayName),
         PolicyResult = tostring(Policy.result),
         GrantControls = tostring(Policy.enforcedGrantControls),
         SessionControls = tostring(Policy.enforcedSessionControls)
| where PolicyResult !in ("notApplied", "notEnabled", "")
| summarize SignIns = count(), Users = dcount(UserId), FailedSignIns = countif(not(Success))
  by PolicyName, PolicyResult, GrantControls, SessionControls
| order by PolicyName asc, SignIns desc
```

## Successful sign-ins with no policy applied (Table)

```kql
_entra_signins
| where Success and ConditionalAccessStatus =~ "notApplied"
| summarize SignIns = count(), IPs = make_set(IPAddress, 20), Countries = make_set(Country, 10),
            Apps = make_set(AppDisplayName, 10), LastSeen = max(TimeGenerated)
  by UserPrincipalName, ClientAppUsed
| order by SignIns desc
```

## Report-only policies that would have blocked (Table)

```kql
_entra_signins
| mv-expand Policy = ConditionalAccessPolicies
| extend PolicyName = tostring(Policy.displayName), PolicyResult = tostring(Policy.result)
| where PolicyResult in ("reportOnlyFailure", "reportOnlyInterrupted")
| summarize SignIns = count(), Users = make_set(UserPrincipalName, 20), Countries = make_set(Country, 10)
  by PolicyName, PolicyResult
| order by SignIns desc
```

## Where MFA came from (Table)

```kql
_entra_signins
| where Success and SignInType == "Interactive"
| summarize SignIns = count(), Users = dcount(UserId)
  by AuthenticationRequirement, AuthenticationRequirementPolicies
| order by SignIns desc
```

This shows whether MFA came from Conditional Access, per-user MFA, security defaults or Identity Protection, and which sign-ins relied on none of them.

## Unmanaged and non-compliant devices (Table)

```kql
_entra_signins
| where Success
| where IsManaged != true or IsCompliant != true
| summarize SignIns = count(), Devices = make_set(DeviceName, 10), OS = make_set(OS, 5),
            IPs = make_set(IPAddress, 10), LastSeen = max(TimeGenerated)
  by UserPrincipalName, TrustType
| order by SignIns desc
```
