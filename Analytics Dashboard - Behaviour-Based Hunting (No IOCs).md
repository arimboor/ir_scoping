# Analytics Dashboard - Behaviour-Based Hunting (No IOCs)

Dec 8, 2026 · @joe

## How it works

This dashboard finds suspicious behaviour without a list of bad IPs or users. Pick a tenant, user or IP in the filter bar, or leave them blank, and it compares activity against that identity's own history or against everyone else. It reuses the existing base queries, `_entra_signins`, `_entra_service_principal_signins` and `_arm_requests`, and the same filter bar, so build it as a separate dashboard with those copied in.

- **Time range:** use 30 days or more. These methods need a baseline; over a few days, everything looks new.
- **Baseline vs recent:** first-seen tiles treat the last quarter of the selected range as "recent" and everything before it as the baseline. With 30 days, that's the last 7.5 days against the 22.5 before.
- **Thresholds:** anomaly sensitivity (2.5), z-score cut-off (3) and the minimum event counts are starting points. Raise them if a tenant is noisy.
- **What it gives you:** leads, not verdicts. Each hit still needs the investigation pages to confirm.

## Page A1: Entra anomalies over time

Builds an hourly series per identity and lets `series_decompose_anomalies` learn its normal daily and weekly rhythm, then flags hours that break it. A spike in failures, or a burst of token refreshes at 3am, shows up without any IOC.

**Anomaly chart for the selected user or IP** (Anomaly chart visual; set the User or IP box)

```kql
_entra_signins
| make-series SignIns = count() default = 0 on TimeGenerated from _startTime to _endTime step 1h
```

The Anomaly chart visual runs the decomposition itself and marks the anomalous points.

**Anomalous hours per user** (Table)

```kql
_entra_signins
| make-series SignIns = count() default = 0,
              Failures = countif(not(Success)) default = 0
    on TimeGenerated from _startTime to _endTime step 1h
    by UserPrincipalName
| extend (SignInAnomaly, SignInScore, SignInBaseline) = series_decompose_anomalies(SignIns, 2.5),
         (FailAnomaly, FailScore, FailBaseline) = series_decompose_anomalies(Failures, 2.5)
| mv-expand TimeGenerated to typeof(datetime), SignIns to typeof(long), Failures to typeof(long),
            SignInAnomaly to typeof(int), SignInScore to typeof(double), SignInBaseline to typeof(double),
            FailAnomaly to typeof(int), FailScore to typeof(double)
| where SignInAnomaly == 1 or FailAnomaly == 1
| where SignIns >= 5 or Failures >= 5
| project TimeGenerated, UserPrincipalName, SignIns, Expected = round(SignInBaseline, 1),
          Failures, SignInScore = round(SignInScore, 1), FailScore = round(FailScore, 1)
| order by FailScore desc, SignInScore desc
```

**Anomalous hours per IP** (Table)

```kql
union _entra_signins, _entra_service_principal_signins
| make-series SignIns = count() default = 0, Identities = dcount(UserId) default = 0
    on TimeGenerated from _startTime to _endTime step 1h
    by IPAddress
| extend (Anomaly, Score, Baseline) = series_decompose_anomalies(Identities, 2.5)
| mv-expand TimeGenerated to typeof(datetime), SignIns to typeof(long), Identities to typeof(long),
            Anomaly to typeof(int), Score to typeof(double), Baseline to typeof(double)
| where Anomaly == 1 and Identities >= 3
| project TimeGenerated, IPAddress, Identities, Expected = round(Baseline, 1), SignIns, Score = round(Score, 1)
| order by Score desc
```

An IP that suddenly touches many more identities than usual is the statistical signature of a spray or a shared phishing proxy.

**Off-hours activity** (Table)

```kql
let totals = _entra_signins
    | where Success
    | summarize Total = count() by UserPrincipalName;
_entra_signins
| where Success
| summarize AtHour = count() by UserPrincipalName, Hour = hourofday(TimeGenerated)
| join kind=inner totals on UserPrincipalName
| extend Share = round(100.0 * AtHour / Total, 2)
| where Total >= 50 and Share < 1
| project UserPrincipalName, HourUtc = Hour, SignInsAtHour = AtHour, PercentOfUserActivity = Share
| order by PercentOfUserActivity asc
```

Lists hours that make up under 1% of a user's successful sign-ins. Hours are UTC, so read them against the user's time zone.

## Page A2: Entra first-seen and rare behaviour

For each user, finds countries, apps, ASNs, user agents, operating systems and resources that appear for the first time in the recent window. Compromised accounts almost always bring something new: a new country, ASN or client.

**New attributes per user** (Table)

```kql
let cutoff = _endTime - (_endTime - _startTime) / 4;
_entra_signins
| where Success
| extend Attr = pack_array(
    strcat("Country: ", Country),
    strcat("ASN: ", ASN),
    strcat("App: ", AppDisplayName),
    strcat("Resource: ", ResourceDisplayName),
    strcat("OS: ", OS),
    strcat("Browser: ", Browser),
    strcat("Client: ", ClientAppUsed))
| mv-expand Attr to typeof(string)
| where not(Attr endswith ": ")
| summarize FirstSeen = min(TimeGenerated), Count = count(), IPs = make_set(IPAddress, 5)
  by UserPrincipalName, Attr
| where FirstSeen >= cutoff
| summarize NewThings = make_list(Attr, 20), NewCount = count(), FirstNew = min(FirstSeen),
            IPs = make_set(IPs, 10)
  by UserPrincipalName
| order by NewCount desc
```

A user with three or four new things at once (new country, new ASN, new browser) is a much stronger lead than one with a single new app.

**Rare across the tenant** (Table)

```kql
_entra_signins
| where Success
| summarize Users = dcount(UserId), SignIns = count(), UserList = make_set(UserPrincipalName, 5),
            LastSeen = max(TimeGenerated)
  by Country, ASN, AppDisplayName
| where Users <= 2
| order by LastSeen desc
```

Country, ASN and app combinations used by only one or two people in the whole tenant.

**Rare user agents** (Table)

```kql
_entra_signins
| where Success and isnotempty(UserAgent)
| summarize Users = dcount(UserId), SignIns = count(), UserList = make_set(UserPrincipalName, 5),
            FirstSeen = min(TimeGenerated)
  by UserAgent
| where Users <= 2
| order by FirstSeen desc
```

**Service principals: new IP, ASN or resource** (Table)

```kql
let cutoff = _endTime - (_endTime - _startTime) / 4;
_entra_service_principal_signins
| where Success
| extend Attr = pack_array(strcat("IP: ", IPAddress), strcat("ASN: ", ASN),
                           strcat("Country: ", Country), strcat("Resource: ", ResourceDisplayName),
                           strcat("Credential: ", CredentialKeyId))
| mv-expand Attr to typeof(string)
| where not(Attr endswith ": ")
| summarize FirstSeen = min(TimeGenerated), Count = count() by ServicePrincipalName, AppId, Attr
| where FirstSeen >= cutoff
| summarize NewThings = make_list(Attr, 20), NewCount = count(), FirstNew = min(FirstSeen)
  by ServicePrincipalName, AppId
| order by NewCount desc
```

## Page A3: Entra outliers across users

Scores every user on several behaviours at once and shows how far each sits from the tenant average, in standard deviations (z-score). A user three or more deviations out on IP count, country count or failures is unusual for this tenant, whatever the absolute numbers. Leave the User box empty on this page, or there's nothing to compare against.

**Outlier scores per user** (Table)

```kql
let per = materialize(
    _entra_signins
    | summarize SignIns = count(), Failures = countif(not(Success)),
                IPs = dcount(IPAddress), Countries = dcount(Country), ASNs = dcount(ASN),
                Apps = dcount(AppDisplayName), Agents = dcount(UserAgent)
      by UserPrincipalName);
let s = toscalar(per | summarize pack_all_stats = pack(
    "mIPs", avg(IPs), "sIPs", stdev(IPs),
    "mCountries", avg(Countries), "sCountries", stdev(Countries),
    "mASNs", avg(ASNs), "sASNs", stdev(ASNs),
    "mFailures", avg(Failures), "sFailures", stdev(Failures),
    "mAgents", avg(Agents), "sAgents", stdev(Agents)));
per
| extend zIPs       = (IPs - todouble(s.mIPs)) / todouble(s.sIPs),
         zCountries = (Countries - todouble(s.mCountries)) / todouble(s.sCountries),
         zASNs      = (ASNs - todouble(s.mASNs)) / todouble(s.sASNs),
         zFailures  = (Failures - todouble(s.mFailures)) / todouble(s.sFailures),
         zAgents    = (Agents - todouble(s.mAgents)) / todouble(s.sAgents)
| extend MaxZ = max_of(zIPs, zCountries, zASNs, zFailures, zAgents)
| where MaxZ >= 3
| project UserPrincipalName, SignIns, Failures, IPs, Countries, ASNs, Agents,
          zIPs = round(zIPs, 1), zCountries = round(zCountries, 1), zASNs = round(zASNs, 1),
          zFailures = round(zFailures, 1), zAgents = round(zAgents, 1), MaxZ = round(MaxZ, 1)
| order by MaxZ desc
```

**Distribution of IPs per user** (Column chart)

```kql
_entra_signins
| where Success
| summarize IPs = dcount(IPAddress) by UserPrincipalName
| summarize Users = count() by IPs
| order by IPs asc
```

Shows the shape of normal. Most users sit in a tight cluster; the long tail on the right is where to look.

**Percentile view** (Table)

```kql
let per = _entra_signins
    | summarize IPs = dcount(IPAddress), Countries = dcount(Country), Failures = countif(not(Success))
      by UserPrincipalName;
let p99 = toscalar(per | summarize percentile(IPs, 99));
let f99 = toscalar(per | summarize percentile(Failures, 99));
per
| where IPs > p99 or Failures > f99
| extend AboveP99 = strcat(iff(IPs > p99, "IPs ", ""), iff(Failures > f99, "Failures", ""))
| order by IPs desc
```

Percentiles are more robust than z-scores when a few service-like accounts skew the average.

## Page A4: Entra pattern mining and regular timing

Lets KQL's machine-learning plugins group sign-ins into patterns, so you see the few shapes behind thousands of rows. Keep the column list short: these plugins work best on five to eight low-cardinality columns.

**What the failures have in common** (Table, autocluster)

```kql
_entra_signins
| where not(Success)
| project Country, ASN, AppDisplayName, ClientAppUsed, FailureReason, OS, Browser
| evaluate autocluster()
```

Each row is a pattern with its share of all failures, for example "wrong password, one ASN, legacy client, 64%". That one line can describe a whole spray.

**What makes failures different from successes** (Table, diffpatterns)

```kql
_entra_signins
| extend Outcome = iff(Success, "Success", "Failure")
| project Outcome, Country, ASN, AppDisplayName, ClientAppUsed, OS, Browser, SignInType
| evaluate diffpatterns(Outcome, "Failure", "Success")
```

Shows the attribute combinations far more common in failures than in normal sign-ins.

**Recent week against the baseline** (Table, diffpatterns)

```kql
let cutoff = _endTime - (_endTime - _startTime) / 4;
_entra_signins
| where Success
| extend Period = iff(TimeGenerated >= cutoff, "Recent", "Baseline")
| project Period, Country, ASN, AppDisplayName, ClientAppUsed, OS, Browser, AuthenticationRequirement
| evaluate diffpatterns(Period, "Recent", "Baseline")
```

The strongest no-IOC view of all: what is new in how people sign in this week compared with before.

**Frequent combinations of successful sign-ins** (Table, basket)

```kql
_entra_signins
| where Success
| project Country, ASN, AppDisplayName, ClientAppUsed, OS, Browser
| evaluate basket(0.01)
```

This describes normal. Sign-ins that match none of these patterns are, by definition, unusual.

**Regular timing: scripts and beaconing** (Table)

```kql
union _entra_signins, _entra_service_principal_signins
| where Success
| project TimeGenerated, UserPrincipalName, IPAddress, SignInType
| order by UserPrincipalName asc, IPAddress asc, TimeGenerated asc
| extend GapSec = iff(UserPrincipalName == prev(UserPrincipalName) and IPAddress == prev(IPAddress),
                      (TimeGenerated - prev(TimeGenerated)) / 1s, real(null))
| summarize Events = count(), AvgGapSec = avg(GapSec), StdGapSec = stdev(GapSec),
            Start = min(TimeGenerated), End = max(TimeGenerated)
  by UserPrincipalName, IPAddress, SignInType
| where Events >= 20 and AvgGapSec > 0
| extend Regularity = round(StdGapSec / AvgGapSec, 3), AvgGapMin = round(AvgGapSec / 60, 1)
| where Regularity < 0.2
| order by Regularity asc
```

People sign in at irregular times; scripts and stolen-token tools often run on a fixed interval. A regularity under 0.2 means the gaps are nearly identical. Expect some legitimate automation and service principals here, so compare against the known ones.

## Page A5: ARM behaviour analytics

The same methods on `_arm_requests`, keyed on the caller's object ID. Column names follow the ARM dashboard (`TIMESTAMP`, `principalOid`, `clientIpAddress`), so match them to yours.

**Anomalous hours of changes per caller** (Table)

```kql
_arm_requests
| where OpType != "Read"
| make-series Changes = count() default = 0, Sensitive = countif(IsSensitive or IsPersistence) default = 0
    on TIMESTAMP from _startTime to _endTime step 1h
    by principalOid
| extend (Anomaly, Score, Baseline) = series_decompose_anomalies(Changes, 2.5)
| mv-expand TIMESTAMP to typeof(datetime), Changes to typeof(long), Sensitive to typeof(long),
            Anomaly to typeof(int), Score to typeof(double), Baseline to typeof(double)
| where Anomaly == 1 and Changes >= 10
| project TIMESTAMP, principalOid, Changes, Expected = round(Baseline, 1), Sensitive, Score = round(Score, 1)
| order by Sensitive desc, Score desc
```

**First-seen operations, IPs and resource groups per caller** (Table)

```kql
let cutoff = _endTime - (_endTime - _startTime) / 4;
_arm_requests
| where OpType != "Read"
| extend Attr = pack_array(strcat("Operation: ", FriendlyName),
                           strcat("IP: ", clientIpAddress),
                           strcat("Resource group: ", ResourceGroup),
                           strcat("Subscription: ", subscriptionId))
| mv-expand Attr to typeof(string)
| where not(Attr endswith ": ")
| summarize FirstSeen = min(TIMESTAMP), Count = count(), Sensitive = countif(IsSensitive or IsPersistence)
  by principalOid, Attr
| where FirstSeen >= cutoff
| summarize NewThings = make_list(Attr, 25), NewCount = count(), SensitiveNew = sum(Sensitive),
            FirstNew = min(FirstSeen)
  by principalOid
| order by SensitiveNew desc, NewCount desc
```

A caller suddenly doing operations they've never done, in resource groups they've never touched, from a new IP, is the classic compromised-identity pattern.

**Rare operations across the tenant** (Table)

```kql
_arm_requests
| where OpType != "Read"
| summarize Callers = dcount(principalOid), Calls = count(), CallerList = make_set(principalOid, 5),
            LastSeen = max(TIMESTAMP)
  by FriendlyName, OpType
| where Callers <= 2
| order by LastSeen desc
```

**Outlier callers** (Table)

```kql
let per = materialize(
    _arm_requests
    | where OpType != "Read"
    | summarize Changes = count(), Resources = dcount(ResourceName), Groups = dcount(ResourceGroup),
                IPs = dcount(clientIpAddress), Sensitive = countif(IsSensitive or IsPersistence)
      by principalOid);
let s = toscalar(per | summarize pack(
    "mR", avg(Resources), "sR", stdev(Resources),
    "mG", avg(Groups), "sG", stdev(Groups),
    "mS", avg(Sensitive), "sS", stdev(Sensitive)));
per
| extend zResources = (Resources - todouble(s.mR)) / todouble(s.sR),
         zGroups    = (Groups - todouble(s.mG)) / todouble(s.sG),
         zSensitive = (Sensitive - todouble(s.mS)) / todouble(s.sS)
| extend MaxZ = max_of(zResources, zGroups, zSensitive)
| where MaxZ >= 3
| project principalOid, Changes, Resources, Groups, IPs, Sensitive,
          zResources = round(zResources, 1), zGroups = round(zGroups, 1),
          zSensitive = round(zSensitive, 1), MaxZ = round(MaxZ, 1)
| order by MaxZ desc
```

**What is new in ARM activity this week** (Table, diffpatterns)

```kql
let cutoff = _endTime - (_endTime - _startTime) / 4;
_arm_requests
| where OpType != "Read"
| extend Period = iff(TIMESTAMP >= cutoff, "Recent", "Baseline")
| project Period, OpType, OpCategory, FriendlyName, ResourceGroup
| evaluate diffpatterns(Period, "Recent", "Baseline")
```
