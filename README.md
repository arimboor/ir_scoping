1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


_arm_requests
| summarize
    ["Total calls"]       = count(),
    ["Callers"]           = dcount(principalOid),
    ["IPs"]               = dcount(clientIpAddress),
    ["Changes"]           = countif(OpType in ("Write", "Delete", "Action")),
    ["Deletes"]           = countif(OpType == "Delete"),
    ["Credential access"] = countif(IsSensitive),
    ["Persistence"]       = countif(IsPersistence)
| evaluate narrow()
| project Metric = Column, Value = toint(Value)



_arm_requests
| extend Kind = iff(OpType == "Read", "Read", "Change")
| summarize Calls = count() by bin(TIMESTAMP, 1h), Kind

_arm_requests
| summarize Calls = count(),
            Changes = countif(OpType != "Read"),
            Sensitive = countif(IsSensitive or IsPersistence),
            IPs = dcount(clientIpAddress)
  by principalOid
| order by Sensitive desc, Changes desc
| take 15

_arm_requests
| summarize Calls = count(),
            Changes = countif(OpType != "Read"),
            Sensitive = countif(IsSensitive or IsPersistence),
            Callers = dcount(principalOid),
            FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by clientIpAddress
| order by Sensitive desc, Changes desc
| take 15


_arm_requests
| where isnotempty(ResourceGroup)
| summarize Calls = count(),
            Changes = countif(OpType != "Read"),
            Sensitive = countif(IsSensitive or IsPersistence),
            Resources = dcount(ResourceName)
  by ResourceGroup
| order by Sensitive desc, Changes desc
| take 15
