1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).




let OpNames = datatable(OpKey:string, FriendlyName:string, OpCategory:string) [
    "MICROSOFT.STORAGE/STORAGEACCOUNTS/LISTKEYS/ACTION", "Storage account keys listed", "Credential access",
    "MICROSOFT.STORAGE/STORAGEACCOUNTS/REGENERATEKEY/ACTION", "Storage account key regenerated", "Credential access",
    "MICROSOFT.STORAGE/STORAGEACCOUNTS/LISTACCOUNTSAS/ACTION", "Storage SAS token generated", "Credential access",
    "MICROSOFT.COGNITIVESERVICES/ACCOUNTS/LISTKEYS/ACTION", "AI services keys listed", "Credential access",
    "MICROSOFT.WEB/SITES/CONFIG/LIST/ACTION", "App settings and secrets read", "Credential access",
    "MICROSOFT.WEB/SITES/PUBLISHXML/ACTION", "Publish profile downloaded", "Credential access",
    "MICROSOFT.CONTAINERSERVICE/MANAGEDCLUSTERS/LISTCLUSTERADMINCREDENTIAL/ACTION", "AKS admin credentials pulled", "Credential access",
    "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE", "Role assigned", "Privilege change",
    "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/DELETE", "Role removed", "Privilege change",
    "MICROSOFT.AUTHORIZATION/ROLEDEFINITIONS/WRITE", "Custom role created or changed", "Privilege change",
    "MICROSOFT.KEYVAULT/VAULTS/ACCESSPOLICIES/WRITE", "Key Vault access policy changed", "Privilege change",
    "MICROSOFT.COMPUTE/VIRTUALMACHINES/RUNCOMMAND/ACTION", "VM run command", "Execution",
    "MICROSOFT.COMPUTE/VIRTUALMACHINES/EXTENSIONS/WRITE", "VM extension installed", "Execution",
    "MICROSOFT.AUTOMATION/AUTOMATIONACCOUNTS/RUNBOOKS/WRITE", "Automation runbook created or changed", "Execution",
    "MICROSOFT.RESOURCES/DEPLOYMENTS/WRITE", "ARM template deployed", "Execution",
    "MICROSOFT.COMPUTE/VIRTUALMACHINES/WRITE", "VM created or changed", "Resource change",
    "MICROSOFT.COMPUTE/VIRTUALMACHINES/DELETE", "VM deleted", "Destruction",
    "MICROSOFT.COMPUTE/DISKS/BEGINGETACCESS/ACTION", "Disk export link created", "Exfiltration",
    "MICROSOFT.COMPUTE/SNAPSHOTS/WRITE", "Disk snapshot created", "Exfiltration",
    "MICROSOFT.NETWORK/NETWORKSECURITYGROUPS/SECURITYRULES/WRITE", "NSG rule added or changed", "Network change",
    "MICROSOFT.SQL/SERVERS/FIREWALLRULES/WRITE", "SQL firewall rule changed", "Network change",
    "MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/DELETE", "Diagnostic logging removed", "Defense evasion"
];


| extend OpKey = toupper(operationName)
| lookup kind=leftouter OpNames on OpKey
| extend FriendlyName = coalesce(FriendlyName, operationName),
         OpCategory = coalesce(OpCategory, "Other")
| project-away OpKey
| extend OpType = case(
    toupper(operationName) endswith "/WRITE",  "Write",
    toupper(operationName) endswith "/DELETE", "Delete",
    toupper(operationName) endswith "/ACTION", "Action",
    toupper(operationName) endswith "/READ",   "Read",
    "Other")


    ===

    _arm_requests
| where OpType in ("Write", "Delete", "Action")
| summarize count() by OpType



_arm_requests
| where OpType in ("Write", "Delete", "Action")
| summarize count() by bin(Timestamp, 1h), OpType

_arm_requests
| where OpType in ("Write", "Delete", "Action")
| summarize Changes = count(), IPs = make_set(clientIpAddress),
            FirstSeen = min(Timestamp), LastSeen = max(Timestamp)
  by principalOid
| order by Changes desc



_arm_requests
| where OpType in ("Write", "Delete", "Action")
| summarize Changes = count(), Operations = make_set(FriendlyName)
  by ResourceGroup, ResourceName
| order by Changes desc

_arm_requests
| where OpType == "Delete"
| project Timestamp, principalOid, clientIpAddress, ResourceGroup, ResourceName, FriendlyName
| order by Timestamp desc

_arm_requests
| where OpType in ("Write", "Delete", "Action")
| project Timestamp, principalOid, clientIpAddress, OpType, FriendlyName,
          ResourceGroup, ResourceName, correlationId
| order by Timestamp desc
