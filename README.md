1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


_arm_requests
| where OpType != "Read"
| extend Stage = case(
    IsSensitive,              "Credential access",
    IsPersistence,            "Persistence",
    OpType == "Delete",       "Delete",
    "Change")
| summarize Calls = count() by bin(TIMESTAMP, 1h), Stage




_arm_requests
| where OpType != "Read"
| order by principalOid asc, clientIpAddress asc, TIMESTAMP asc
| extend NewSession = iff(principalOid != prev(principalOid)
                          or clientIpAddress != prev(clientIpAddress)
                          or TIMESTAMP - prev(TIMESTAMP) > 30m, 1, 0)
| extend SessionId = row_cumsum(NewSession)
| summarize Start = min(TIMESTAMP), End = max(TIMESTAMP), Calls = count(),
            Actions = make_set(FriendlyName, 20), Resources = make_set(ResourceName, 20)
  by SessionId, principalOid, clientIpAddress
| project-away SessionId
| order by Start asc

_arm_requests
| where OpType != "Read"
| extend Stage = case(
    IsSensitive,              "Credential access",
    IsPersistence,            "Persistence",
    OpType == "Delete",       "Delete",
    "Change")
| project TIMESTAMP, Stage, principalOid, clientIpAddress, OpType, FriendlyName,
          ResourceGroup, ResourceName, correlationId
| order by TIMESTAMP asc

