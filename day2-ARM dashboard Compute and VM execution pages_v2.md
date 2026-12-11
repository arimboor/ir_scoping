# ARM dashboard: Compute and VM execution pages

Dec 11, 2026 · @joe

## Purpose

These five pages add a compute and VM execution view to the general ARM dashboard. They answer one question: who used the Azure control plane to run code on, log into, or open up a VM, and how did they get the rights to do it.

They cover Run Command (classic, managed and Arc), VM extensions, other access paths such as serial console, JIT and NSG changes, the role assignments behind them, and one timeline per suspect caller. Same pattern as the other pages: pick the regional cluster and database, filter by tenant ID, then everything else.

## Parameters and base query

Every query builds on the dashboard's existing `_arm_requests` base query and its filter bar, so the column names match: `TIMESTAMP`, `principalOid`, `operationName`, `clientIpAddress`, `resourceUri`, `correlationId`, plus the derived `ResourceGroup`, `ResourceName`, `FriendlyName`, `OpCategory`, `OpType` and `PersistType`. One new parameter and one new base query are added.

| Parameter | Purpose |
| --- | --- |
| Existing filter bar | Time range, `_tenantId`, `_subscriptionId`, `_username` (principal object ID), `_operationsName`, `_callerIPAddress`, `_resourceGroup`; unchanged |
| `_vmName` (new) | Free text, blank default; filters to one VM or Arc machine. Leave blank on page 3, since NSG, disk and public IP rows have no VM name |

```kusto
// New base query: _compute
// VM, scale set, Arc and access-path operations, on top of _arm_requests
_arm_requests
| extend Op = toupper(operationName)
| where Op has_any (dynamic([
    "MICROSOFT.COMPUTE/VIRTUALMACHINES",
    "MICROSOFT.COMPUTE/VIRTUALMACHINESCALESETS",
    "MICROSOFT.HYBRIDCOMPUTE/MACHINES",
    "MICROSOFT.SERIALCONSOLE",
    "JITNETWORKACCESSPOLICIES",
    "MICROSOFT.NETWORK/NETWORKSECURITYGROUPS",
    "MICROSOFT.NETWORK/BASTIONHOSTS",
    "MICROSOFT.NETWORK/PUBLICIPADDRESSES",
    "MICROSOFT.NETWORK/NETWORKINTERFACES",
    "MICROSOFT.COMPUTE/DISKS",
    "MICROSOFT.COMPUTE/SNAPSHOTS"]))
| extend VM = extract(@"(?i)/(?:virtualMachines|machines)/([^/]+)", 1, resourceUri)
| where isempty(_vmName) or VM =~ _vmName
```

To tell a service principal from a managed identity, look up the `principalOid` in the Entra service principal list. Managed identities have servicePrincipalType = ManagedIdentity, and their calls come from Azure IPs, not external ones.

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
_compute
| where Op has_any ("/RUNCOMMAND/ACTION", "/RUNCOMMANDS/WRITE", "/RUNCOMMANDS/DELETE")
| project TIMESTAMP, VM, FriendlyName, operationName, principalOid, clientIpAddress,
          ResourceGroup, correlationId
| order by TIMESTAMP asc
```

```kusto
// First-seen callers and IPs for Run Command
_compute
| where Op has_any ("/RUNCOMMAND/ACTION", "/RUNCOMMANDS/WRITE")
| summarize FirstSeen = min(TIMESTAMP), LastSeen = max(TIMESTAMP),
            Runs = dcount(correlationId), VMs = make_set(VM), IPs = make_set(clientIpAddress)
         by principalOid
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
_compute
| where Op has "/EXTENSIONS/"
| extend Extension = ResourceName
| extend Risk = case(
    Extension has_any ("CustomScript", "RunCommand", "DSC"), "Code execution",
    Extension has "VMAccess", "Credential reset",
    Extension has_any ("AADLogin", "AADSSHLogin"), "Login path",
    Extension has_any ("MDE", "Monitoring", "AzureMonitor") and OpType == "Delete", "Security tooling removed",
    "Other")
| project TIMESTAMP, VM, Extension, Risk, OpType, principalOid, clientIpAddress, ResourceGroup
| order by TIMESTAMP asc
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
// Leave _vmName blank for this page
_compute
| where Op has_any (dynamic([
    "SERIALPORTS/CONNECT", "JITNETWORKACCESSPOLICIES/INITIATE",
    "SECURITYRULES/WRITE", "PUBLICIPADDRESSES/WRITE", "BASTIONHOSTS",
    "DISKS/BEGINGETACCESS", "SNAPSHOTS/WRITE"]))
    or Op == "MICROSOFT.COMPUTE/VIRTUALMACHINES/WRITE"
| project TIMESTAMP, FriendlyName, ResourceGroup, ResourceName, principalOid, clientIpAddress, correlationId
| order by TIMESTAMP asc
```

The NSG rule details (port, source) are in the request properties, not in these columns. Add your table's properties column to the project line to see them.

## Page 4: Who could do it

Question: how did the caller get rights to run code on the VM, and when?

Run Command needs `Microsoft.Compute/virtualMachines/runCommand/action`, which comes with Virtual Machine Contributor, Contributor, Owner and some custom roles. It runs as SYSTEM or root on the VM.

Tiles:

- **Role assignment changes:** `Microsoft.Authorization/roleAssignments/write` and `/delete` at VM, resource group, subscription or management group scope. Flag any that grant a compute-capable role to a page 1 caller.
- **Role definition changes:** `Microsoft.Authorization/roleDefinitions/write`; a custom role quietly given `runCommand/action`.
- **Caller profile:** for each suspect caller, every ARM operation in the window by operation, IP and day. Shows what else the identity touched, such as `listKeys` or Key Vault.
- **IP spread:** distinct IPs and ASNs per caller per day. Many IPs on one app ID is the stolen-secret pattern.

```kusto
_arm_requests
| where toupper(operationName) has_any ("ROLEASSIGNMENTS/WRITE", "ROLEASSIGNMENTS/DELETE",
                                       "ROLEDEFINITIONS/WRITE", "ELEVATEACCESS/ACTION")
| extend Scope = extract(@"(?i)^(.*)/providers/Microsoft\.Authorization", 1, resourceUri)
| project TIMESTAMP, FriendlyName, Scope, principalOid, clientIpAddress, resourceUri, correlationId
| order by TIMESTAMP asc
```

`principalOid` here is who made the change. Which identity got the role is in the request body, not these columns.

```kusto
// Caller profile: set _username to the suspect principalOid in the filter bar
_arm_requests
| summarize Count = count(), IPs = make_set(clientIpAddress),
            First = min(TIMESTAMP), Last = max(TIMESTAMP),
            ResourceGroups = make_set(ResourceGroup)
         by FriendlyName, OpCategory, OpType
| order by First asc
```

Role assignments inherited from the subscription or management group don't show on the VM's own access page, so read the scope column. AzureHound output covers the same path from the identity side.

## Page 5: Timeline

Question: in what order did it happen?

One table, oldest first, of every event from pages 1 to 4 for the suspect callers, IPs or VMs, each tagged with its page. Export it as CSV and merge with the MDE, SQL and Windows event timelines for the report.

```kusto
// Set _username or _callerIPAddress in the filter bar first
_arm_requests
| where OpType != "Read"
| extend Op = toupper(operationName)
| extend Category = case(
    Op has_any ("/RUNCOMMAND/", "/RUNCOMMANDS/"), "Run Command",
    Op has "/EXTENSIONS/", "Extension",
    Op has_any ("SERIALPORTS", "JITNETWORK", "SECURITYRULES", "PUBLICIPADDRESSES", "BASTION"), "Access path",
    Op has_any ("BEGINGETACCESS", "SNAPSHOTS"), "Disk access",
    Op has "MICROSOFT.AUTHORIZATION", "Permissions",
    isnotempty(PersistType), "Persistence",
    OpCategory)
| project TIMESTAMP, Category, FriendlyName, PersistType, ResourceGroup, ResourceName,
          principalOid, clientIpAddress, correlationId
| order by TIMESTAMP asc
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
