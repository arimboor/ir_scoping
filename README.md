1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


| extend Op = toupper(operationName)
| extend AbuseType = case(
    Op contains "LOCATIONS/USAGES/READ" or Op contains "QUOTAS/READ",   "Quota check",
    OpType == "Read",                                                   "",
    Op contains "QUOTAS/WRITE" or Op contains "SUPPORTTICKETS/WRITE",   "Quota increase or support ticket",
    Op contains "VIRTUALMACHINESCALESETS/WRITE",                        "Scale set created or changed",
    Op contains "COMPUTE/VIRTUALMACHINES/WRITE",                        "VM created or changed",
    Op contains "BATCH/BATCHACCOUNTS",                                  "Batch account or pool",
    Op contains "CONTAINERINSTANCE/CONTAINERGROUPS/WRITE",              "Container instance created",
    Op contains "MANAGEDCLUSTERS/WRITE" or Op contains "AGENTPOOLS/WRITE", "AKS cluster or node pool",
    Op contains "MACHINELEARNINGSERVICES/WORKSPACES/COMPUTES/WRITE",    "ML compute created",
    Op contains "COGNITIVESERVICES/ACCOUNTS/DEPLOYMENTS/WRITE",         "AI model deployed",
    Op contains "WEB/SERVERFARMS/WRITE",                                "App Service plan created or scaled",
    Op contains "SUBSCRIPTION/ALIASES/WRITE",                           "New subscription created",
    Op contains "MANAGEMENTGROUPS/SUBSCRIPTIONS/WRITE",                 "Subscription moved",
    Op contains "SUBSCRIPTION/CANCEL" or Op contains "SUBSCRIPTION/RENAME", "Subscription cancelled or renamed",
    Op startswith "MICROSOFT.BILLING/" and not(Op contains "CHECKACCESS"), "Billing change",
    "")
| extend IsAbuse = isnotempty(AbuseType)
| project-away Op





_arm_requests
| where IsAbuse
| summarize Calls = count() by AbuseType
| order by Calls desc


_arm_requests
| where IsAbuse
| summarize Calls = count() by bin(TIMESTAMP, 1h), AbuseType

_arm_requests
| where IsAbuse
| summarize Calls = count(), Types = make_set(AbuseType), IPs = make_set(clientIpAddress),
            Resources = dcount(ResourceName), FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by principalOid
| order by Calls desc



_arm_requests
| where IsAbuse and AbuseType !in ("Quota check", "Billing change")
| summarize FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP),
            Callers = make_set(principalOid), Types = make_set(AbuseType)
  by SubscriptionId, ResourceGroup, ResourceName
| order by FirstSeen asc


_arm_requests
| where AbuseType in ("New subscription created", "Subscription moved",
                      "Subscription cancelled or renamed", "Billing change",
                      "Quota increase or support ticket")
| project TIMESTAMP, principalOid, clientIpAddress, AbuseType, operationName, resourceUri
| order by TIMESTAMP desc

_arm_requests
| where IsAbuse
| project TIMESTAMP, principalOid, clientIpAddress, AbuseType, OpType,
          ResourceGroup, ResourceName, correlationId
| order by TIMESTAMP desc

