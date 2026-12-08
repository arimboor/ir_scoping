# Entra Dashboard - Page 3 Risky and Unusual Locations

Dec 8, 2026 · @joe

Where sign-ins came from and which ones Entra or the patterns flag. Needs `_entra_signins` (and the map also uses `_entra_service_principal_signins`) from the setup document. VPNs and cloud egress IPs cause impossible-travel false positives, so check the IPs before escalating.

## Sign-in map (Map visual: latitude Lat, longitude Lon, size by SignIns)

```kql
union _entra_signins, _entra_service_principal_signins
| where isnotnull(Lat)
| summarize SignIns = count(), Failed = countif(not(Success)), Identities = dcount(UserId),
            Lat = take_any(Lat), Lon = take_any(Lon)
  by Country, City
```

## Sign-ins by country (Bar chart)

```kql
_entra_signins
| extend Result = iff(Success, "Success", "Failure")
| summarize SignIns = count() by Country, Result
| order by SignIns desc
```

## Users signing in from several countries (Table)

```kql
_entra_signins
| where Success
| summarize Countries = make_set(Country, 10), CountryCount = dcount(Country),
            IPs = dcount(IPAddress), LastSeen = max(TimeGenerated)
  by UserPrincipalName
| where CountryCount > 1
| order by CountryCount desc
```

## Impossible travel (Table)

```kql
_entra_signins
| where Success and isnotnull(Lat)
| project TimeGenerated, UserPrincipalName, IPAddress, Country, City, Lat, Lon
| order by UserPrincipalName asc, TimeGenerated asc
| extend PrevUser = prev(UserPrincipalName), PrevTime = prev(TimeGenerated),
         PrevIP = prev(IPAddress), PrevCountry = prev(Country),
         PrevLat = prev(Lat), PrevLon = prev(Lon)
| where UserPrincipalName == PrevUser and Country != PrevCountry
| extend Km = geo_distance_2points(Lon, Lat, PrevLon, PrevLat) / 1000,
         Hours = (TimeGenerated - PrevTime) / 1h
| extend KmPerHour = iff(Hours > 0, Km / Hours, 999999.0)
| where Km > 500 and KmPerHour > 900
| project TimeGenerated, UserPrincipalName, PrevCountry, PrevIP, Country, IPAddress,
          Km = round(Km), Hours = round(Hours, 2)
| order by TimeGenerated desc
```

## Risky sign-ins (Table)

```kql
_entra_signins
| where IsRisky
| project TimeGenerated, UserPrincipalName, IPAddress, Country, AppDisplayName,
          RiskLevelDuringSignIn, RiskState, Success, FailureReason
| order by TimeGenerated desc
```

## Suspicious user agents (Table)

```kql
_entra_signins
| where SuspiciousAgent
| summarize SignIns = count(), Users = make_set(UserPrincipalName, 20), Apps = make_set(AppDisplayName, 10),
            FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
  by UserAgent, IPAddress
| order by LastSeen desc
```

An axios or python user agent on a successful user sign-in is a common sign of a phishing proxy replaying a stolen session.
