# Entra Dashboard - Setup (Parameters and Base Queries)

Dec 8, 2026 · @joe

Set this up before adding any page. Every tile on pages 1 to 8 starts with one of these two base queries, and both read the parameters below.

## Step 1: Data sources

In edit mode, add a data source for the cluster that holds the Entra sign-in logs. The base queries reach each database through the entity group, so one data source is enough.

## Step 2: Parameters

All show on all pages, with a **blank default value**. A default is a real filter value, not a hint. User and IP boxes take comma-separated lists.

| Label | Variable name | Type | Data type |
| --- | --- | --- | --- |
| Time range | `_startTime` / `_endTime` | Time range (built in) | datetime |
| Tenant ID | `_tenantId` | Free text | string |
| User (UPN or object ID, comma separated) | `_user` | Free text | string |
| App (name or app ID) | `_app` | Free text | string |
| IP address (comma separated) | `_ip` | Free text | string |
| Result code | `_resultType` | Free text | string |
| Country (two-letter code) | `_country` | Free text | string |
| Sign-in type | `_signInType` | Single selection, fixed values: Interactive, Non-interactive, with "All" | string |
| Session ID | `_sessionId` | Free text | string |
| Token ID (uti) | `_uti` | Free text | string |

## Step 3: Base query \_entra\_signins (users)

In edit mode, open **Base queries**, add a new one, set the variable name to `_entra_signins`, pick the data source and paste this in. Replace the `cluster("...").database("...")` entries with your databases. If one of your databases lacks a table, remove that line from the union.

```kql
// ---------- Filter lists ----------
let userList = split(tolower(replace_string(_user, " ", "")), ",");
let ipList   = split(replace_string(_ip, " ", ""), ",");
// ---------- Common failure codes ----------
let ErrorCodes = datatable(ResultType:string, FailureReason:string) [
    "50126",  "Wrong username or password",
    "50053",  "Account locked (smart lockout)",
    "50057",  "Account disabled",
    "50055",  "Password expired",
    "50034",  "User not found in tenant",
    "50074",  "MFA required (prompted)",
    "50076",  "MFA required by policy or location",
    "500121", "MFA failed or denied",
    "50158",  "External security challenge not met",
    "53003",  "Blocked by Conditional Access",
    "50097",  "Device authentication required",
    "50140",  "Keep me signed in prompt (interrupt)",
    "50173",  "Grant expired, fresh sign-in needed",
    "70043",  "Refresh token expired (sign-in frequency)"
];
// ---------- Make both user tables the same shape ----------
let Norm = (T:(*), kind:string) {
    T
    | where TimeGenerated between (_startTime .. _endTime)
    | project TimeGenerated,
        SignInType = kind,
        TenantId = tostring(column_ifexists("AADTenantId", "")),
        UserPrincipalName = tostring(column_ifexists("UserPrincipalName", "")),
        UserId = tostring(column_ifexists("UserId", "")),
        AppDisplayName = tostring(column_ifexists("AppDisplayName", "")),
        AppId = tostring(column_ifexists("AppId", "")),
        ResourceDisplayName = tostring(column_ifexists("ResourceDisplayName", "")),
        IPAddress = tostring(column_ifexists("IPAddress", "")),
        ResultType = tostring(column_ifexists("ResultType", "")),
        ResultDescription = tostring(column_ifexists("ResultDescription", "")),
        Location = tostring(column_ifexists("Location", "")),
        LocationDetails = parse_json(tostring(column_ifexists("LocationDetails", ""))),
        DeviceDetail = parse_json(tostring(column_ifexists("DeviceDetail", ""))),
        UserAgent = tostring(column_ifexists("UserAgent", "")),
        ClientAppUsed = tostring(column_ifexists("ClientAppUsed", "")),
        ConditionalAccessStatus = tostring(column_ifexists("ConditionalAccessStatus", "")),
        ConditionalAccessPolicies = parse_json(tostring(column_ifexists("ConditionalAccessPolicies", ""))),
        AuthenticationRequirement = tostring(column_ifexists("AuthenticationRequirement", "")),
        AuthenticationRequirementPolicies = tostring(column_ifexists("AuthenticationRequirementPolicies", "")),
        AuthenticationDetails = parse_json(tostring(column_ifexists("AuthenticationDetails", ""))),
        AuthenticationProcessingDetails = tostring(column_ifexists("AuthenticationProcessingDetails", "")),
        AuthenticationProtocol = tostring(column_ifexists("AuthenticationProtocol", "")),
        OriginalTransferMethod = tostring(column_ifexists("OriginalTransferMethod", "")),
        IncomingTokenType = tostring(column_ifexists("IncomingTokenType", "")),
        TokenProtection = tostring(parse_json(tostring(column_ifexists("TokenProtectionStatusDetails", ""))).signInSessionStatus),
        RiskLevelDuringSignIn = tostring(column_ifexists("RiskLevelDuringSignIn", "")),
        RiskState = tostring(column_ifexists("RiskState", "")),
        UniqueTokenIdentifier = tostring(column_ifexists("UniqueTokenIdentifier", "")),
        SessionId = tostring(column_ifexists("SessionId", "")),
        ClientSessionId = tostring(column_ifexists("ClientSessionId", "")),
        CorrelationId = tostring(column_ifexists("CorrelationId", "")),
        UserType = tostring(column_ifexists("UserType", "")),
        CrossTenantAccessType = tostring(column_ifexists("CrossTenantAccessType", "")),
        HomeTenantId = tostring(column_ifexists("HomeTenantId", "")),
        ASN = tostring(column_ifexists("AutonomousSystemNumber", ""))
};
// ---------- Databases ----------
let SignInDBs = entity_group [cluster("...").database("..."), cluster("...").database("...")];
macro-expand isfuzzy=true SignInDBs as X
(
    union isfuzzy=true
        Norm(X.SigninLogs, "Interactive"),
        Norm(X.AADNonInteractiveUserSignInLogs, "Non-interactive")
)
// ---------- Filters ----------
| where isempty(_tenantId) or TenantId =~ _tenantId
| where isempty(_user) or tolower(UserPrincipalName) in (userList) or tolower(UserId) in (userList)
| where isempty(_app) or AppDisplayName contains _app or AppId =~ _app
| where isempty(_ip) or IPAddress in (ipList)
| where isempty(_resultType) or ResultType == _resultType
| where isempty(_signInType) or SignInType == _signInType
| where isempty(_sessionId) or SessionId =~ _sessionId
| where isempty(_uti) or UniqueTokenIdentifier == _uti
// ---------- Location and device ----------
| extend Country = coalesce(tostring(LocationDetails.countryOrRegion), Location),
         City    = tostring(LocationDetails.city),
         Lat     = todouble(LocationDetails.geoCoordinates.latitude),
         Lon     = todouble(LocationDetails.geoCoordinates.longitude),
         OS      = tostring(DeviceDetail.operatingSystem),
         Browser = tostring(DeviceDetail.browser),
         DeviceId = tostring(DeviceDetail.deviceId),
         DeviceName = tostring(DeviceDetail.displayName),
         IsManaged = tobool(DeviceDetail.isManaged),
         IsCompliant = tobool(DeviceDetail.isCompliant),
         TrustType = tostring(DeviceDetail.trustType)
| where isempty(_country) or Country =~ _country
// ---------- Labels the pages rely on ----------
| extend Success = ResultType == "0",
         MfaUsed = AuthenticationRequirement =~ "multiFactorAuthentication",
         IsRisky = RiskLevelDuringSignIn in~ ("medium", "high") or RiskState =~ "atRisk",
         KmsiInterrupt = ResultType == "50140",
         IsCaeToken = AuthenticationProcessingDetails matches regex @"(?i)Is CAE Token\W+value\W+True",
         SuspiciousAgent = UserAgent has_any (dynamic(["python", "curl", "axios", "go-http-client",
                                                       "okhttp", "node-fetch", "libwww"])),
         LegacyAuth = ClientAppUsed in~ ("Exchange ActiveSync", "IMAP4", "POP3", "Authenticated SMTP",
                                         "Other clients", "Exchange Web Services", "MAPI Over HTTP",
                                         "Offline Address Book", "Outlook Anywhere (RPC over HTTP)", "AutoDiscover")
| lookup kind=leftouter ErrorCodes on ResultType
| extend FailureReason = iff(Success, "", coalesce(FailureReason, ResultDescription, ResultType))
```

## Step 4: Base query \_entra\_service\_principal\_signins (apps)

Add a second base query with the variable name `_entra_service_principal_signins`. It copies the service principal name and ID into `UserPrincipalName`, `UserId` and `AppDisplayName`, so it unions cleanly with `_entra_signins` on the overview and timeline pages.

```kql
// ---------- Filter lists ----------
let userList = split(tolower(replace_string(_user, " ", "")), ",");
let ipList   = split(replace_string(_ip, " ", ""), ",");
// ---------- Common app failure codes ----------
let ErrorCodes = datatable(ResultType:string, FailureReason:string) [
    "7000215", "Invalid client secret",
    "7000222", "Client secret expired",
    "700016",  "App not found in tenant",
    "53003",   "Blocked by Conditional Access"
];
// ---------- Databases ----------
let SignInDBs = entity_group [cluster("...").database("..."), cluster("...").database("...")];
macro-expand isfuzzy=true SignInDBs as X
(
    X.AADServicePrincipalSignInLogs
    | where TimeGenerated between (_startTime .. _endTime)
    | project TimeGenerated,
        SignInType = "Service principal",
        TenantId = tostring(column_ifexists("AADTenantId", "")),
        ServicePrincipalName = tostring(column_ifexists("ServicePrincipalName", "")),
        ServicePrincipalId = tostring(column_ifexists("ServicePrincipalId", "")),
        AppId = tostring(column_ifexists("AppId", "")),
        ResourceDisplayName = tostring(column_ifexists("ResourceDisplayName", "")),
        IPAddress = tostring(column_ifexists("IPAddress", "")),
        ResultType = tostring(column_ifexists("ResultType", "")),
        ResultDescription = tostring(column_ifexists("ResultDescription", "")),
        Location = tostring(column_ifexists("Location", "")),
        LocationDetails = parse_json(tostring(column_ifexists("LocationDetails", ""))),
        CredentialKeyId = tostring(column_ifexists("ServicePrincipalCredentialKeyId", "")),
        ClientCredentialType = tostring(column_ifexists("ClientCredentialType", "")),
        ConditionalAccessStatus = tostring(column_ifexists("ConditionalAccessStatus", "")),
        UniqueTokenIdentifier = tostring(column_ifexists("UniqueTokenIdentifier", "")),
        CorrelationId = tostring(column_ifexists("CorrelationId", "")),
        ASN = tostring(column_ifexists("AutonomousSystemNumber", ""))
)
// ---------- Same core names as _entra_signins ----------
| extend UserPrincipalName = ServicePrincipalName,
         UserId = ServicePrincipalId,
         AppDisplayName = ServicePrincipalName
// ---------- Filters ----------
| where isempty(_tenantId) or TenantId =~ _tenantId
| where isempty(_user) or tolower(ServicePrincipalName) in (userList) or tolower(ServicePrincipalId) in (userList)
| where isempty(_app) or ServicePrincipalName contains _app or AppId =~ _app
| where isempty(_ip) or IPAddress in (ipList)
| where isempty(_resultType) or ResultType == _resultType
| where isempty(_uti) or UniqueTokenIdentifier == _uti
| extend Country = coalesce(tostring(LocationDetails.countryOrRegion), Location),
         City    = tostring(LocationDetails.city),
         Lat     = todouble(LocationDetails.geoCoordinates.latitude),
         Lon     = todouble(LocationDetails.geoCoordinates.longitude)
| where isempty(_country) or Country =~ _country
| extend Success = ResultType == "0"
| lookup kind=leftouter ErrorCodes on ResultType
| extend FailureReason = iff(Success, "", coalesce(FailureReason, ResultDescription, ResultType))
```

## Step 5: Check it works

Add a temporary tile with `_entra_signins | take 10`, then another with `_entra_service_principal_signins | take 10`, every box empty. If either comes back empty, check the table names in your databases and that no parameter has a default value. Then delete the test tiles and start on Page 1.
