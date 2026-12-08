1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


| extend Op = toupper(operationName)
| extend PersistType = iff(OpType == "Read", "", case(
    Op contains "ELEVATEACCESS/ACTION",                "Elevated to User Access Admin",
    Op contains "ROLEASSIGNMENTS/WRITE",               "Role assigned",
    Op contains "ROLEDEFINITIONS/WRITE",               "Custom role created or changed",
    Op contains "REGISTRATIONASSIGNMENTS/WRITE"
      or Op contains "REGISTRATIONDEFINITIONS/WRITE",  "Lighthouse delegation to another tenant",
    Op contains "USERASSIGNEDIDENTITIES/WRITE",        "Managed identity created",
    Op contains "FEDERATEDIDENTITYCREDENTIALS/WRITE",  "Federated credential added",
    Op contains "EXTENSIONS/WRITE",                    "VM extension installed",
    Op contains "RUNCOMMAND",                          "VM run command",
    Op contains "AUTOMATIONACCOUNTS/RUNBOOKS/WRITE"
      or Op contains "AUTOMATIONACCOUNTS/WEBHOOKS/WRITE"
      or Op contains "AUTOMATIONACCOUNTS/SCHEDULES/WRITE", "Automation runbook, webhook or schedule",
    Op contains "LOGIC/WORKFLOWS/WRITE",               "Logic app created or changed",
    Op contains "WEB/SITES/FUNCTIONS/WRITE",           "Function created or changed",
    Op contains "ACCESSPOLICIES/WRITE",                "Key Vault access policy changed",
    Op contains "SECURITYRULES/WRITE"
      or Op contains "FIREWALLRULES/WRITE",            "Network or firewall rule opened",
    Op contains "DEPLOYMENTS/WRITE",                   "ARM template deployed",
    Op contains "DIAGNOSTICSETTINGS/DELETE",           "Logging removed",
    ""))
| extend IsPersistence = isnotempty(PersistType)
| project-away Op






_arm_requests
| where IsPersistence
| summarize Calls = count() by PersistType
| order by Calls desc


_arm_requests
| where PersistType in ("Role assigned", "Custom role created or changed",
                        "Elevated to User Access Admin", "Lighthouse delegation to another tenant",
                        "Key Vault access policy changed", "Federated credential added")
| project TIMESTAMP, principalOid, clientIpAddress, PersistType, OpType, resourceUri
| order by TIMESTAMP desc

_arm_requests
| where PersistType in ("VM extension installed", "VM run command")
| project TIMESTAMP, principalOid, clientIpAddress, PersistType, ResourceGroup, ResourceName, resourceUri
| order by TIMESTAMP desc


_arm_requests
| where IsPersistence
| summarize Calls = count(), Types = make_set(PersistType), IPs = make_set(clientIpAddress),
            FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by principalOid
| order by Calls desc

let ids = _arm_requests
    | where PersistType == "ARM template deployed"
    | distinct correlationId;
_arm_deployments
| where correlationId in~ (ids)
| take 500

_arm_requests
| where IsPersistence
| project TIMESTAMP, principalOid, clientIpAddress, PersistType, OpType,
          ResourceGroup, ResourceName, correlationId
| order by TIMESTAMP desc

