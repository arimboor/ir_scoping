# Azure Arc investigations

Dec 12, 2026 · @joe

## What Arc is

Azure Arc projects servers outside Azure (on-prem, other clouds) into ARM as `Microsoft.HybridCompute/machines`. The Connected Machine agent (`himds`, `gc_service`, `extensionservice`) runs on the server, holds a managed identity for it, and executes Run Command and extensions sent from Azure, usually as SYSTEM or root. So anyone with the right Azure role can run code on on-prem servers without touching the on-prem network.

## Evidence sources

| Source | Where | What it shows |
| --- | --- | --- |
| ARM Activity Log | Azure | `Microsoft.HybridCompute/machines/runCommands/write`, `extensions/write` and `delete`, `machines/write` (onboarding, settings), `machines/delete`, role assignments on machines |
| Agent logs (Windows) | `C:\ProgramData\AzureConnectedMachineAgent\Log\` (himds.log, azcmagent.log, gc\_agent.log, gc\_ext.log) | Agent connections, token requests, extension downloads and runs |
| Extension logs (Windows) | `C:\ProgramData\GuestConfig\extension_logs\` and `C:\Packages\Plugins\` | Each extension's actions and output |
| Run Command (Windows) | `C:\ProgramData\GuestConfig\extension_logs\Microsoft.CPlat.Core.RunCommandHandlerWindows\`, `C:\Packages\Plugins\Microsoft.CPlat.Core.RunCommandHandlerWindows\` | Scripts and their status |
| Agent and extension logs (Linux) | `/var/opt/azcmagent/log/`, `/var/lib/GuestConfig/extension_logs/` | Same on Linux |
| Local OS logs and MDE | Security, System, MDE | Processes started by the agent's extension handlers, logons, services |
| Entra | Managed identity sign-ins | Tokens requested with the machine's identity |

## What these logs show and miss

- **Show:** who sent Run Command or extensions to which machine and when (ARM); what ran and its output (agent and extension logs, MDE).
- **Miss:** script content in ARM; activity after local logs rolled or were deleted; use of the machine's managed identity token from the server itself unless Entra sign-ins are checked.

## What you can assume

- **Arc Run Command or extension writes by an unexpected identity** are remote code execution on the on-prem server.
- **A compromised Azure identity with Contributor, Azure Connected Machine Resource Administrator or Arc-related roles** can reach every Arc server in its scope.
- **A compromised Arc server** can request tokens for its managed identity and act in Azure with that identity's roles.
- **New Arc machines onboarded unexpectedly** may be attacker machines placed inside the tenant's management plane.

## Attack paths and evidence

| Attack | Evidence to look for |
| --- | --- |
| Azure to on-prem code execution | ARM `machines/runCommands/write` or `extensions/write` (CustomScriptExtension, RunCommandHandler) by unusual callers; agent extension logs and MDE show the child processes as SYSTEM |
| Managed identity theft from the server | On the server, requests to the local token endpoint (himds on port 40342) by non-agent processes; Entra managed identity sign-ins for the machine at odd times; ARM calls by that identity |
| Rogue onboarding | `machines/write` creating new machines from unknown IPs; onboarding service principal used from attacker infrastructure |
| Extension removal (blinding) | `extensions/delete` for MDE, Azure Monitor Agent or Defender for Servers |
| Agent tampering | `azcmagent disconnect` or config changes on the server; agent service stopped; local extensions allowlist or guest configuration turned off |
| Lateral movement on-prem | After Arc execution, logons from the server to others and AD activity (on-prem AD doc) |

## Correlation

- **ARM to host:** Run Command or extension write time in ARM, then the extension handler log and process creation on the server within a minute or two.
- **Caller to identity:** the ARM caller's Entra sign-in shows how the Azure identity was compromised.
- **Host to Azure:** managed identity sign-ins and ARM calls by the machine's identity after a server compromise.
- **Host to AD:** the Arc server's own logons and Kerberos activity, if it is domain-joined.
- **Extension inventory:** the ARM dashboard's Arc Machine Extensions tables (writes and deletes on `Microsoft.HybridCompute`) give the fleet view.

## Blast radius

- **Confirmed:** Arc machines with proven Run Command or extension execution; actions proven by the machines' managed identities.
- **Potential:** every Arc machine in the compromised identity's scope; every Azure resource the machines' managed identities can reach; the on-prem network and AD reachable from those servers.

## Containment

- **Compromised Azure identity** → disable it and remove its roles on Arc machines (Entra and ARM docs).
- **Executed code on a server** → isolate the server in MDE, collect agent and extension logs plus memory, then investigate as an on-prem compromise.
- **Limit Arc execution** → use the agent's local config to restrict extensions (`azcmagent config set extensions.allowlist`) or disable Run Command where not needed; scope Arc roles tightly.
- **Managed identity** → remove excess roles from Arc machine identities.
- **Rogue machines** → delete the Arc resources and rotate the onboarding service principal.
- **Blinding** → reinstall removed security extensions and alert on extension deletes.

## Field reference: ARM operations

| Operation | Meaning |
| --- | --- |
| `Microsoft.HybridCompute/machines/write` | Machine onboarded or settings changed |
| `Microsoft.HybridCompute/machines/delete` | Machine removed from Arc |
| `Microsoft.HybridCompute/machines/runCommands/write`, `/delete` | Run Command created, run or removed |
| `Microsoft.HybridCompute/machines/extensions/write`, `/delete` | Extension installed, changed or removed |
| `Microsoft.HybridCompute/machines/assessPatches/action`, `installPatches/action` | Patching actions (also run code on the host) |
| `Microsoft.HybridCompute/privateLinkScopes/*` | Private link changes |

```kusto
// Arc execution and extension changes on your dashboard tables
_arm_requests
| where operationName has "Microsoft.HybridCompute/machines" and OpType != "Read"
| extend Machine = extract(@"(?i)/machines/([^/]+)", 1, resourceUri)
| project TIMESTAMP, Machine, FriendlyName, operationName, principalOid, clientIpAddress
| order by TIMESTAMP asc
```
