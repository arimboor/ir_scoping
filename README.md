1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


| extend Method = toupper(tostring(split(operationName, "/")[0]))
| extend OpType = case(
    Method == "GET",                                   "Read",
    Method == "POST" and (toupper(operationName) endswith "/BATCH"
        or toupper(operationName) contains "RESOURCEGRAPH/RESOURCES"), "Read",
    Method in ("PUT", "PATCH"),                        "Write",
    Method == "DELETE",                                "Delete",
    Method == "POST",                                  "Action",
    "Other")



    _arm_http
| where OpType == "Read"
| summarize Calls = count(), FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by clientIpAddress, operationName
| order by clientIpAddress asc, FirstSeen asc

