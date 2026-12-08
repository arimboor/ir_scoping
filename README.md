1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


| extend IsSensitive = OpCategory in ("Credential access", "Exfiltration")
    or toupper(operationName) has_any (dynamic(["LISTKEYS", "LISTACCOUNTSAS", "LISTSERVICESAS",
        "LISTCREDENTIAL", "LISTCLUSTERADMINCREDENTIAL", "LISTCLUSTERUSERCREDENTIAL",
        "LISTCONNECTIONSTRINGS", "LISTSECRETS", "PUBLISHXML", "BEGINGETACCESS", "REGENERATEKEY"]))



===


_arm_requests
| where IsSensitive
| summarize count() by FriendlyName
| order by count_ desc

_arm_requests
| where IsSensitive
| summarize count() by bin(TIMESTAMP, 1h), FriendlyName

_arm_requests
| where IsSensitive
| summarize Calls = count(), Operations = make_set(FriendlyName),
            IPs = make_set(clientIpAddress), Resources = dcount(ResourceName),
            FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by principalOid
| order by Calls desc

_arm_requests
| where IsSensitive
| summarize Calls = count(), Operations = make_set(FriendlyName),
            Callers = make_set(principalOid), LastSeen = max(TIMESTAMP)
  by ResourceGroup, ResourceName
| order by LastSeen desc

_arm_requests
| where IsSensitive
| project TIMESTAMP, principalOid, clientIpAddress, FriendlyName, ResourceGroup, ResourceName, correlationId
| order by TIMESTAMP desc
