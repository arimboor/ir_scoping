# ARM dashboard: Compute and VM execution pages

Dec 11, 2026 · @joe

## Purpose

These five pages add a compute and VM execution view to the general ARM dashboard. They answer one question: who used the Azure control plane to run code on, log into, or open up a VM, and how did they get the rights to do it.

They cover Run Command (classic, managed and Arc), VM extensions, other access paths such as serial console, JIT and NSG changes, the role assignments behind them, and one timeline per suspect caller. Same pattern as the other pages: pick the regional cluster and database, filter by tenant ID, then everything else.

## Parameters and base query

Column names below follow `AzureActivity` in Log Analytics. Map them to the custom ARM tables in the Request database, the same way as the other ARM pages.

| Parameter | Purpose |
| --- | --- |
| Database / tenant ID | Same as the main ARM dashboard |
| TimeRange | Default: 30 days back from the customer's first report |
| VMName | Multi-value, free text; matched against the end of the resource ID |
| SuspectCaller | UPN, app ID or object ID; multi-value, fed from page 1 |
| SuspectIP | Multi-value, fed from pages 1 and 4 |

```kusto
// Compute base: everything that touches VMs, scale sets, Arc machines and their access paths
let ComputeOps = AzureActivity
| where TimeGenerated between (_startTime .. _endTime)
| where OperationNameValue has_any (
    "MICROSOFT.COMPUTE/VIRTUALMACHINES",
    "MICROSOFT.COMPUTE/VIRTUALMACHINESCALESETS",
    "MICROSOFT.HYBRIDCOMPUTE/MACHINES",
    "MICROSOFT.SERIALCONSOLE",
    "MICROSOFT.SECURITY/LOCATIONS/JITNETWORKACCESSPOLICIES",
    "MICROSOFT.NETWORK/NETWORKSECURITYGROUPS",
    "MICROSOFT.NETWORK/BASTIONHOSTS",
    "MICROSOFT.NETWORK/PUBLICIPADDRESSES",
    "MICROSOFT.NETWORK/NETWORKINTERFACES",
    "MICROSOFT.COMPUTE/DISKS",
    "MICROSOFT.COMPUTE/SNAPSHOTS")
| extend VM = tostring(split(_ResourceId, "/")[8])
| where isempty(_VMName) or VM in~ (_VMName)
| extend CallerType = case(
    Caller has "@", "User",
    Caller matches regex @"^[0-9a-fA-F-]{36}$", "App or managed identity",
    "Other");
```

To tell a service principal from a managed identity, join the caller object ID against the Entra service principal list. Managed identities have servicePrincipalType = ManagedIdentity.

## Page 1: Run Command

Question: who ran commands on which VM, from where, and did it work?

| Operation | What it is |
| --- | --- |
| `Microsoft.Compute/virtualMachines/runCommand/action` | Classic Run Command (portal, `az vm run-command invoke`) |
| `Microsoft.Compute/virtualMachines/runCommands/write` | Managed Run Command created or updated (`az vm run-command create`) |
| `Microsoft.Compute/virtualMachines/runCommands/delete` | Managed Run Command deleted, possible clean-up |
| `Microsoft.Compute/virtualMachineScaleSets/virtualMachines/runCommand/action` | Run Command on a scale set instance |
| `Microsoft.HybridCompute/machines/runCommands/write` | Run Command on an Arc-connected server |

Tiles:

- **Run Command events table:** time, VM, operation, caller, caller type, caller IP, status, correlation ID.
- **Run Commands per VM per day:** bar chart; spikes show hands-on-keyboard sessions.
- **Callers and IPs:** distinct IPs per caller. One app ID from many IPs points to a stolen secret used from outside.
- **First-seen:** callers or IPs whose first Run Command falls inside the incident window.

```kusto
ComputeOps
| where OperationNameValue has_any ("/RUNCOMMAND/ACTION", "/RUNCOMMANDS/WRITE", "/RUNCOMMANDS/DELETE")
| where ActivityStatusValue in~ ("Start", "Accept", "Success", "Succeeded", "Failure", "Failed")
| project TimeGenerated, VM, OperationNameValue, Caller, CallerType, CallerIpAddress,
          ActivityStatusValue, CorrelationId, _ResourceId
| order by TimeGenerated asc
```

```kusto
// First-seen callers and IPs for Run Command
ComputeOps
| where OperationNameValue has_any ("/RUNCOMMAND/ACTION", "/RUNCOMMANDS/WRITE")
| summarize FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated),
            Runs = dcount(CorrelationId), VMs = make_set(VM), IPs = make_set(CallerIpAddress)
         by Caller, CallerType
| order by FirstSeen asc
```

The Activity Log has the who, when and where, but not the script. For managed Run Command, the script and its output stay on the resource until deleted: `az vm run-command list --vm-name <vm> -g <rg> --expand instanceView`. Classic Run Command scripts are only on the VM itself.

## Page 2: VM extensions

Question: was any extension added or changed that runs code, resets credentials or opens a login path?

All of these show as `Microsoft.Compute/virtualMachines/extensions/write` (or `Microsoft.HybridCompute/machines/extensions/write` on Arc). The extension type is the last part of the resource ID.

| Extension | Why it matters |
| --- | --- |
| CustomScriptExtension / CustomScript | Downloads and runs a script as SYSTEM or root |
| RunCommandWindows / RunCommandLinux | Installed by managed Run Command; first install time marks first use on that VM |
| VMAccessAgent / VMAccessForLinux | Resets local admin password or SSH key; a quick way in over RDP |
| AADLoginForWindows / AADSSHLoginForLinux | Enables Entra sign-in to the VM |
| DSC / Desired State Configuration | Pushes configuration, can run arbitrary code |
| MDE.Windows / MicrosoftMonitoringAgent / AzureMonitorWindowsAgent | Removal or change can mean defence evasion |

Tiles:

- **Extension changes table:** time, VM, extension name, write or delete, caller, caller IP, status.
- **Security tooling removed:** deletes of monitoring or Defender extensions.
- **Rare extensions:** extension types seen on fewer than three VMs in the tenant.

```kusto
ComputeOps
| where OperationNameValue has "/EXTENSIONS/"
| extend Extension = tostring(split(_ResourceId, "/")[-1])
| extend Risk = case(
    Extension has_any ("CustomScript", "RunCommand", "DSC"), "Code execution",
    Extension has "VMAccess", "Credential reset",
    Extension has_any ("AADLogin", "AADSSHLogin"), "Login path",
    Extension has_any ("MDE", "Monitoring", "AzureMonitor") and OperationNameValue endswith "DELETE", "Security tooling removed",
    "Other")
| project TimeGenerated, VM, Extension, Risk, OperationNameValue, Caller, CallerIpAddress, ActivityStatusValue
| order by TimeGenerated asc
```

## Page 3: Other VM access paths

Question: did anyone open another way in, or take the disk away?

| Operation | What it shows |
| --- | --- |
| `Microsoft.SerialConsole/serialPorts/connect/action` | Serial console session; works even with RDP blocked |
| `Microsoft.Security/locations/jitNetworkAccessPolicies/initiate/action` | JIT access requested; the request holds the source IP and port |
| `Microsoft.Network/networkSecurityGroups/securityRules/write` | New or changed NSG rule, for example 3389 opened to the internet |
| `Microsoft.Network/publicIPAddresses/write` and `networkInterfaces/write` | Public IP attached to a VM |
| `Microsoft.Network/bastionHosts/*` | Bastion created or changed |
| `Microsoft.Compute/disks/beginGetAccess/action` | Disk SAS URL created, the disk can be downloaded |
| `Microsoft.Compute/snapshots/write` | Snapshot taken, often before a disk export |
| `Microsoft.Compute/virtualMachines/write` | VM config changed (identity added, OS profile, boot diagnostics) |

Tiles:

- **Access path events table:** time, operation, VM or resource, caller, caller IP, status.
- **Exposure changes:** NSG rule writes where the rule allows 3389, 22, 1433 or 5985/5986 from `*`, `Internet` or `0.0.0.0/0`. The rule details sit in the request properties.
- **Disk exfiltration:** `beginGetAccess` or snapshot writes by anyone other than known backup identities.

```kusto
ComputeOps
| where OperationNameValue has_any (
    "SERIALPORTS/CONNECT", "JITNETWORKACCESSPOLICIES/INITIATE",
    "SECURITYRULES/WRITE", "PUBLICIPADDRESSES/WRITE", "BASTIONHOSTS",
    "DISKS/BEGINGETACCESS", "SNAPSHOTS/WRITE")
    or OperationNameValue =~ "MICROSOFT.COMPUTE/VIRTUALMACHINES/WRITE"
| project TimeGenerated, OperationNameValue, Resource = tostring(split(_ResourceId, "/")[-1]),
          Caller, CallerIpAddress, ActivityStatusValue, Properties
| order by TimeGenerated asc
```

## Page 4: Who could do it

Question: how did the caller get rights to run code on the VM, and when?

Run Command needs `Microsoft.Compute/virtualMachines/runCommand/action`, which comes with Virtual Machine Contributor, Contributor, Owner and some custom roles. It runs as SYSTEM or root on the VM.

Tiles:

- **Role assignment changes:** `Microsoft.Authorization/roleAssignments/write` and `/delete` at VM, resource group, subscription or management group scope. Flag any that grant a compute-capable role to a page 1 caller.
- **Role definition changes:** `Microsoft.Authorization/roleDefinitions/write`; a custom role quietly given `runCommand/action`.
- **Caller profile:** for each suspect caller, every ARM operation in the window by operation, IP and day. Shows what else the identity touched, such as `listKeys` or Key Vault.
- **IP spread:** distinct IPs and ASNs per caller per day. Many IPs on one app ID is the stolen-secret pattern.

```kusto
AzureActivity
| where TimeGenerated between (_startTime .. _endTime)
| where OperationNameValue has_any ("MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS", "MICROSOFT.AUTHORIZATION/ROLEDEFINITIONS")
| extend Req = parse_json(tostring(parse_json(Properties).requestbody))
| extend PrincipalId = tostring(Req.Properties.PrincipalId),
         RoleDefinitionId = tostring(Req.Properties.RoleDefinitionId),
         Scope = tostring(Req.Properties.Scope)
| project TimeGenerated, OperationNameValue, Caller, CallerIpAddress, PrincipalId, RoleDefinitionId, Scope, ActivityStatusValue
| order by TimeGenerated asc
```

```kusto
// Caller profile: everything the suspect identity did
AzureActivity
| where TimeGenerated between (_startTime .. _endTime)
| where Caller in~ (_SuspectCaller)
| summarize Count = count(), IPs = make_set(CallerIpAddress), First = min(TimeGenerated), Last = max(TimeGenerated)
         by OperationNameValue
| order by First asc
```

Role assignments inherited from the subscription or management group don't show on the VM's own access page, so read the scope column. AzureHound output covers the same path from the identity side.

## Page 5: Timeline

Question: in what order did it happen?

One table, oldest first, of every event from pages 1 to 4 for the suspect callers, IPs or VMs, each tagged with its page. Export it as CSV and merge with the MDE, SQL and Windows event timelines for the report.

```kusto
AzureActivity
| where TimeGenerated between (_startTime .. _endTime)
| where Caller in~ (_SuspectCaller) or CallerIpAddress in (_SuspectIP)
    or _ResourceId has_any (_VMName)
| extend Category = case(
    OperationNameValue has_any ("/RUNCOMMAND/", "/RUNCOMMANDS/"), "Run Command",
    OperationNameValue has "/EXTENSIONS/", "Extension",
    OperationNameValue has_any ("SERIALPORTS", "JITNETWORK", "SECURITYRULES", "PUBLICIPADDRESSES", "BASTION"), "Access path",
    OperationNameValue has_any ("BEGINGETACCESS", "SNAPSHOTS"), "Disk access",
    OperationNameValue has "MICROSOFT.AUTHORIZATION", "Permissions",
    OperationNameValue has "LISTKEYS", "Key retrieval",
    "Other")
| where ActivityStatusValue !in~ ("Start")   // keep one row per operation
| project TimeGenerated, Category, OperationNameValue,
          Resource = tostring(split(_ResourceId, "/")[-1]),
          Caller, CallerIpAddress, ActivityStatusValue, CorrelationId
| order by TimeGenerated asc
```

## What ARM can't show

ARM logs show who called the control plane, not what ran inside the VM. Pull these from the VM or from other logs.

| Gap | Where to look |
| --- | --- |
| Classic Run Command script and output | `C:\Packages\Plugins\Microsoft.CPlat.Core.RunCommandWindows\<version>\Downloads` and `\Status`; collect early, later runs overwrite them |
| Extension logs | `C:\WindowsAzure\Logs\Plugins\<extension>\<version>\` and `C:\WindowsAzure\Logs\WaAppAgent.log` |
| Managed Run Command script and output | On the resource itself until deleted: `az vm run-command list --expand instanceView` |
| Processes started by Run Command | MDE timeline: parent process under `C:\Packages\Plugins`, running as SYSTEM |
| How the caller authenticated | Entra service principal or managed identity sign-in logs for the caller's app ID |
| Linux equivalents | `/var/lib/waagent/run-command/download/` and `/var/log/azure/run-command/` |
