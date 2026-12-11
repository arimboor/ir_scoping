# ARM dashboard: Resources and Subscriptions page

Dec 11, 2026 · @joe

## How to use this page

Put the malicious IPs (`_callerIPAddress`) or the bad principal ID (`_username`) in the filter bar. Tiles 1 to 8 then show everything that actor touched, from subscription down to individual resource. Tiles 9 to 13 cover the gaps: roles, network, web app credentials, Automation and deployments, and logging. All tiles run on the existing `_arm_requests` base query.

- Every tile leaves out reads. Remove the `OpType != "Read"` line to see recon too, but expect far more rows.
- For child resources such as VM extensions, ResourceType shows the parent (`Microsoft.Compute/virtualMachines`) and the child's name lands in ResourceName.

## Tile 1: Subscriptions touched (Table)

```kusto
_arm_requests
| where OpType != "Read"
| summarize Calls = count(), ResourceGroups = dcount(ResourceGroup), Resources = dcount(ResourceName),
            FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by subscriptionId
| order by Calls desc
```

## Tile 2: Resource groups touched (Table)

```kusto
_arm_requests
| where OpType != "Read"
| summarize Calls = count(), Resources = dcount(ResourceName),
            Writes = countif(OpType == "Write"), Deletes = countif(OpType == "Delete"), Actions = countif(OpType == "Action"),
            FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by subscriptionId, ResourceGroup
| order by Deletes desc, Calls desc
```

## Tile 3: Resources touched (Table)

The blast-radius list for the report: each resource and what was done to it.

```kusto
_arm_requests
| where OpType != "Read"
| extend ResourceType = extract(@"(?i)/providers/([^/]+/[^/]+)", 1, resourceUri)
| summarize Calls = count(), Operations = make_set(FriendlyName),
            FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by subscriptionId, ResourceGroup, ResourceType, ResourceName
| order by FirstSeen asc
```

## Tile 4: Resource types (Bar chart)

The spread at a glance: storage, web apps, VMs, Automation and so on.

```kusto
_arm_requests
| where OpType != "Read"
| extend ResourceType = extract(@"(?i)/providers/([^/]+/[^/]+)", 1, resourceUri)
| summarize Calls = count() by ResourceType
| order by Calls desc
```

## Tile 5: Which IP touched which resource group (Table)

Shows whether each malicious IP worked one area or roamed across the estate.

```kusto
_arm_requests
| where OpType != "Read"
| summarize Calls = count(), Resources = dcount(ResourceName), Operations = make_set(FriendlyName, 20),
            FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by clientIpAddress, subscriptionId, ResourceGroup
| order by clientIpAddress asc, FirstSeen asc
```

## Tile 6: Resources deleted (Table)

Destructive actions for the report: what is gone and who removed it.

```kusto
_arm_requests
| where OpType == "Delete"
| extend ResourceType = extract(@"(?i)/providers/([^/]+/[^/]+)", 1, resourceUri)
| project TIMESTAMP, subscriptionId, ResourceGroup, ResourceType, ResourceName, FriendlyName,
          principalOid, clientIpAddress, correlationId
| order by TIMESTAMP asc
```

## Tile 7: Resources possibly created by the actor (Table)

Resources whose first write in the window came from the filtered actor. A write also covers updates, so confirm each one in the portal or Resource Graph before calling it new.

```kusto
_arm_requests
| where OpType == "Write"
| summarize FirstWrite = min(TIMESTAMP), Writes = count(), Operations = make_set(FriendlyName)
  by subscriptionId, ResourceGroup, ResourceName, resourceUri
| extend ResourceType = extract(@"(?i)/providers/([^/]+/[^/]+)", 1, resourceUri)
| project FirstWrite, subscriptionId, ResourceGroup, ResourceType, ResourceName, Writes, Operations
| order by FirstWrite asc
```

## Tile 8: Activity over time by resource group (Time chart)

Shows when each resource group was hit, so the order of the intrusion stands out.

```kusto
_arm_requests
| where OpType != "Read"
| summarize Calls = count() by bin(TIMESTAMP, 1h), ResourceGroup
```

## Gap tiles

These cover what the other pages miss: role changes, network exposure, web app credentials, Automation and deployments, and logging being turned off. Same filter bar, same `_arm_requests` base.

## Tile 9: Role and access changes (Table)

Who granted or removed roles, at what scope. A grant to the bad principal, or by it, is how access widened.

```kusto
_arm_requests
| where toupper(operationName) has_any ("ROLEASSIGNMENTS/WRITE", "ROLEASSIGNMENTS/DELETE",
        "ROLEDEFINITIONS/WRITE", "ELEVATEACCESS/ACTION", "ACCESSPOLICIES/WRITE",
        "USERASSIGNEDIDENTITIES/WRITE", "FEDERATEDIDENTITYCREDENTIALS/WRITE")
| extend Scope = coalesce(extract(@"(?i)^(.*)/providers/Microsoft\.Authorization", 1, resourceUri), resourceUri)
| project TIMESTAMP, FriendlyName, operationName, Scope, principalOid, clientIpAddress, correlationId
| order by TIMESTAMP asc
```

The identity that received the role is in the request body, not these columns. PIM activations don't appear here; they're in the Entra audit logs.

## Tile 10: Network and exposure changes (Table)

NSG rules, firewall rules, public IPs and private endpoints. Look for ports like 3389, 22, 1433 or 5985 opened to the internet.

```kusto
_arm_requests
| where OpType in ("Write", "Delete")
| where toupper(operationName) has_any ("SECURITYRULES", "NETWORKSECURITYGROUPS/WRITE",
        "FIREWALLRULES", "PUBLICIPADDRESSES", "NETWORKINTERFACES/WRITE",
        "PRIVATEENDPOINTCONNECTIONS", "NETWORKACLS", "VIRTUALNETWORKRULES")
| extend ResourceType = extract(@"(?i)/providers/([^/]+/[^/]+)", 1, resourceUri)
| project TIMESTAMP, FriendlyName, OpType, ResourceGroup, ResourceType, ResourceName, principalOid, clientIpAddress
| order by TIMESTAMP asc
```

Rule details (port, source range) are in the request properties; add that column to see them.

## Tile 11: Web app credentials and config (Table)

publishxml hands over deployment credentials, host listKeys the function master key, config and sites writes change the app. These survive disabling the service principal, so each app here needs its publish profile and keys reset.

```kusto
_arm_requests
| where operationName has "Microsoft.Web"
| where OpType != "Read"
| extend Risk = case(
    operationName has_any ("publishxml", "publishingcredentials"), "Deployment credentials taken",
    operationName has_any ("listkeys", "listsecrets", "config/list"), "Keys or settings read",
    operationName has_any ("config/write", "basicPublishingCredentialsPolicies"), "Config changed",
    operationName has_any ("sites/write", "deployments", "sourcecontrols"), "App or code changed",
    OpType == "Delete", "Deleted",
    "Other")
| summarize Calls = count(), Risks = make_set(Risk), Operations = make_set(FriendlyName),
            FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP)
  by ResourceGroup, ResourceName
| order by FirstSeen asc
```

What changed in a config write isn't in ARM. Use Change Analysis or Resource Graph `resourcechanges` (about 14 days).

## Tile 12: Automation and deployments (Table)

Runbooks, webhooks and schedules keep running after the service principal is disabled; a webhook can be called from anywhere without signing in. Template deployments can create identities, roles or VMs.

```kusto
_arm_requests
| where OpType != "Read"
| where toupper(operationName) has_any ("MICROSOFT.AUTOMATION/", "MICROSOFT.RESOURCES/DEPLOYMENTS",
        "MICROSOFT.LOGIC/WORKFLOWS", "WEB/SITES/FUNCTIONS/WRITE")
| project TIMESTAMP, FriendlyName, operationName, ResourceGroup, ResourceName, principalOid, clientIpAddress, correlationId
| order by TIMESTAMP asc
```

For each runbook, read its code and the identity it runs as. For each deployment, check its history for what it created.

## Tile 13: Logging and protection changes (Table)

Diagnostic settings removed, locks deleted, policies changed. These usually come just before or after the noisy part.

```kusto
_arm_requests
| where OpType in ("Write", "Delete")
| where toupper(operationName) has_any ("DIAGNOSTICSETTINGS", "MICROSOFT.AUTHORIZATION/LOCKS",
        "POLICYASSIGNMENTS", "POLICYEXEMPTIONS", "MICROSOFT.SECURITY/PRICINGS",
        "MICROSOFT.SECURITY/SETTINGS", "MICROSOFT.INSIGHTS/ACTIVITYLOGALERTS")
| project TIMESTAMP, FriendlyName, OpType, ResourceGroup, ResourceName, principalOid, clientIpAddress
| order by TIMESTAMP asc
```

`Microsoft.Security/pricings` writes can mean a Defender plan was turned off.
