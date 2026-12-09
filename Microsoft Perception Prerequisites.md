# Microsoft Perception Prerequisites

As of Dec 9, 2026

## Concept

Microsoft Perception is a generally available multi-agent security system inside the Microsoft Defender portal. It was called Project Perception until Ignite 2026.

Its agents work in three teams that form a closed loop: red finds gaps, blue detects and investigates, green fixes and hardens.

| Team | Agent | What it does |
| --- | --- | --- |
| Red | Recon Agent | Maps the environment like an attacker: attack paths, choke points, valuable assets, misconfigurations, excess permissions. |
| Red | Web App Pen Test Agent (preview) | Assesses configured web applications. |
| Blue | Triage Agent | Classifies alerts as true or false positive, with reasoning; learns from analyst feedback (email alerts only). |
| Blue | Threat Intelligence Agent | Extracts attack patterns, indicators and threat intel objects, and works out how to defend or respond. |
| Blue | Attack Investigation Agent | Rebuilds the full attack story: verdict, timeline, techniques, IOCs, affected entities. |
| Blue | Detection Authoring Agent | Finds coverage gaps and writes new detection rules. |
| Green | Posture Prioritization Agent | Ranks posture issues by real-world risk and says what to fix first. |
| Green | Identity Risk Reduction Agent | Finds identity protection gaps and recommends Conditional Access changes for admin approval. |

There is no dedicated threat hunting agent.

**Playbooks** drive the work. A playbook gives a team of agents objectives and chains them, each agent's output feeding the next. Playbooks are predefined and managed by Microsoft; customers can't create, edit or delete them. All run manually, and some can run from automation rules. Work can also start from natural-language chat or by running one agent directly.

**Human approval** is built in: agents pause before high-impact actions, and analysts approve, reject, redirect or stop sessions. The one exception is the Triage Agent, which closes alerts it judges false positive on its own when automatic triggering is on.

Example: the Protect Against a Threat playbook runs:

1. Threat Intelligence Agent analyzes relevant campaigns and actors.
2. Recon Agent maps attack paths against that intelligence.
3. Posture Prioritization Agent ranks the fixes.
4. Detection Authoring Agent adds detections; Attack Investigation Agent investigates any incidents found.

## Architecture

Agents reach data only through their own identity and unified RBAC.

```
+--------------------------------------------------------------------------+
|                    Analysts in the Defender portal                       |
|  Start work from chat, an agent or a playbook; approve or reject actions |
+--------------------------------------------------------------------------+
           | start work                         ^ approval requests
           v                                    |
+--------------------------------------------------------------------------+
| Microsoft Perception                                                     |
|  +--------------------------------------------------------------------+  |
|  |                 Playbooks (Microsoft-managed)                      |  |
|  |       Chain agents in sequence; each output feeds the next         |  |
|  +--------------------------------------------------------------------+  |
|        |                         |                         |             |
|        v                         v                         v             |
|  +--------------+   +---------------------------+   +-----------------+  |
|  | Red team     |   | Blue team                 |   | Green team      |  |
|  | Recon        |   | Triage, Threat Intel      |   | Posture Prior.  |  |
|  | Web App Pen  |   | Attack Investigation      |   | Identity Risk   |  |
|  | Test         |   | Detection Authoring       |   | Reduction       |  |
|  +--------------+   +---------------------------+   +-----------------+  |
+--------------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------------+
|              Entra Agent ID + agent user, one per agent                  |
|  Custom unified RBAC role per agent; reads only workloads with           |
|  unified RBAC active. Blocked by Conditional Access or lifecycle         |
|  policies means sessions fail.                                           |
+--------------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------------+
| Data sources                                                             |
|  Defender for Endpoint | Defender for Identity | Defender for Office 365 |
|  Defender for Cloud Apps | Defender for Cloud | Sentinel (optional)      |
+--------------------------------------------------------------------------+
```

Analysts start work and approve actions in the Defender portal; playbooks drive the agent teams; every agent reaches data only through its own Entra identity and unified RBAC role.

## Prerequisites

A tenant needs an E5 or E7 license, pay-as-you-go billing, Defender unified RBAC active on at least one workload, and an Entra Security Administrator to run setup.

### Licensing and billing

| Item | Required? | Details |
| --- | --- | --- |
| Microsoft 365 E5 or E7 | Required | In eligible tenants, Perception appears in the Defender portal navigation. |
| Pay-as-you-go billing | Required | Enabled inside setup; no billing permissions needed. Without it, chat, sessions, the API and the MCP server are blocked. |
| Security Copilot | Not required | If a workspace exists, Perception uses its geography. The Triage Agent turns on some Security Copilot plugins automatically. |
| Pricing | Usage-based | Consumption-based: pay-as-you-go or an AI Flex Plan; usage counts toward MACC. A cost estimator and usage dashboard are in the Defender portal. Exact rates: see Manage Perception costs. |

### Microsoft Defender

| Item | Required? | Details |
| --- | --- | --- |
| Defender products per agent | Depends on agent | Each agent needs the products behind the data it reads; see Data sources. |
| Device group access | Setting | "Allow agents to access all device groups" gives agents all Defender for Endpoint devices; off = ungrouped devices only. |
| Microsoft Sentinel | Optional | "Allow agents to access Sentinel data" grants the primary workspace; off = no Sentinel data. |
| Alert tuning rules | Triage Agent | Disable tuning rules that auto-resolve alerts the agent should triage; it skips resolved alerts. |

### Unified RBAC

Unified RBAC is the Defender portal's own permission model, not an Entra role. Roles are built in the Defender portal (System > Permissions) and assigned to Entra users and groups. It only covers the Defender portal, not Purview or the Exchange admin center.

- Agents can only read workloads where unified RBAC is active. At least one must be active to finish setup; Microsoft recommends all.
- Workloads that can be activated: Defender for Endpoint P2, Identity, Office 365 P2, Vulnerability Management, Cloud, Cloud Apps, Exposure Management and Sentinel. Defender for Cloud and Exposure Management are active by default.
- Sentinel caveat: if Sentinel permissions go to service principals or GDAP groups, Microsoft advises not activating Sentinel in unified RBAC yet.
- Setup creates a custom unified RBAC role per agent, scoped to the alert types chosen.

#### How to activate unified RBAC (portal)

Activation is portal-only: Microsoft documents no PowerShell or API to switch workloads on. It needs at least Entra Security Administrator.

Option A, from the Permissions page:

1. Sign in to the Microsoft Defender portal (security.microsoft.com).
2. Go to **System > Permissions**.
3. Under **Microsoft Defender XDR**, select **Roles**.
4. Select **Activate workloads** on the banner, or **Workload settings** at the top.
5. Turn on the toggle for each workload. For Sentinel, select **View Workspaces** and pick the workspaces.
6. Select **Activate** on the confirmation.

Option B, from Settings:

1. Go to **System > Settings > Microsoft Defender XDR**.
2. Under **General**, select **Permissions and roles**.
3. Turn on each workload's toggle (Sentinel: **View Workspaces**), then **Activate**.

Before activating:

- Create or import roles first. Once a workload is active, its old per-product roles stop applying and only unified RBAC roles count.
- Exchange Online permissions need Defender for Office 365 active first.
- To roll back, turn the toggle off; the old permission model returns.

#### Managing roles by script (Microsoft Graph beta)

Roles and role assignments, not activation, can be scripted through the Defender provider in Microsoft Graph beta. Permission needed: RoleManagement.Read.Defender to read, RoleManagement.ReadWrite.Defender to change. Beta APIs aren't supported for production.

```powershell
Connect-MgGraph -Scopes "RoleManagement.ReadWrite.Defender"

# List Defender unified RBAC roles
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/beta/roleManagement/defender/roleDefinitions"

# List role assignments
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/beta/roleManagement/defender/roleAssignments"

# List available permission actions per service
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/beta/roleManagement/defender/resourceNamespaces"
```

[Placeholder] Exact request bodies for creating a role or assignment: check the Graph beta reference before use.

### Microsoft Entra

**Roles for people**

| Task | Role needed |
| --- | --- |
| Set up Perception, activate unified RBAC, configure blue and green agents | Security Administrator (Entra ID) |
| Start sessions and view manually started sessions | Security Reader |
| View automatically triggered sessions | At least the same unified RBAC permissions as the agent |
| Run an agent | By default, anyone holding all its required unified RBAC permissions; otherwise run and view access assigned per agent |
| Red team agents | Separate roles per agent: [Placeholder] see Recon Agent setup |

**Identities created for agents**

| Identity | Created by | Purpose |
| --- | --- | --- |
| Entra Agent ID, one per agent | Setup, automatically | The agent's own identity; can be changed later. |
| Agent user, one per agent | Setup, automatically | The user object the agent acts as. |
| Entra security group for device groups | Admin, manually | If Defender for Endpoint device groups are used, add the agent identity to a group assigned to every device group it needs. |

**Before setup, check nothing blocks agent identities:**

- [ ] Conditional Access policies that target all agent identities or all agent users
- [ ] Cleanup or lifecycle automation that disables inactive or unrecognized identities
- [ ] The Entra Agent ID default inactivity policy
- [ ] Extra resource access setup doesn't grant, such as Purview DLP alerts

If an agent's sessions start failing, copy its agent ID and agentic user ID from its Identity section and check both in the Entra admin center and audit logs.

**Data residency:** no region choice at setup. Data is stored in the geography nearest the tenant, or the Security Copilot geography. EU-stored data is processed in the EU.

## Data sources

Agents read only what their identity is permitted to, through workloads with unified RBAC active. Microsoft documents per-workload sources only for the Triage Agent so far.

### Triage Agent

Each row needs that product licensed and its workload active in unified RBAC.

| Workload / product | Alert types it triages | Agent permissions (Security operations group) |
| --- | --- | --- |
| Defender for Office 365 Plan 2 | Email and collaboration: user-reported phish, malicious URL clicks | Security Copilot (read), Security data basics (read), Alerts (manage), Email & collaboration metadata (read), Emails associated with alerts (read) |
| Defender for Identity + Defender for Cloud Apps | Identity: password spray, AiTM, BEC, token and session cookie theft, suspicious device registration | Security Copilot (read), Security data basics (read), Alerts (manage) |
| Defender for Cloud Apps | Cloud apps: suspicious OAuth apps, consent abuse, service principal credential abuse, Graph API activity | Security Copilot (read), Security data basics (read), Alerts (manage) |
| Defender for Endpoint | Endpoint: only "Suspicious PowerShell command line" for now | Security Copilot (read), Security data basics (read), Alerts (manage) |
| Defender for Cloud | Cloud, containers and Kubernetes | Security Copilot (read), Security data basics (read), Alerts (manage) |

Other Triage Agent requirements:

- Security Copilot plugins turned on automatically: Defender XDR, Microsoft Threat Intelligence, Triage Agent, Phishing Triage Agent.
- For email alerts: "Monitor reported messages in Outlook" on, the "Email reported by user as malware or phish" alert policy enabled, and the built-in auto-resolve tuning rule disabled.

### Other agents

| Agent | Data sources | Status |
| --- | --- | --- |
| Threat Intelligence Agent | [Placeholder] Which TI feeds; whether third-party TI can be added | Not documented |
| Attack Investigation Agent | [Placeholder] Alerts, incidents and security signals across Defender; exact workloads not listed | Not documented |
| Detection Authoring Agent | [Placeholder] Which workloads it writes detections for | Not documented |
| Recon Agent | [Placeholder] Azure subscriptions set during its configuration | Partly documented |
| Web App Pen Test Agent | [Placeholder] Web apps set during its configuration | Partly documented |
| Posture Prioritization Agent | [Placeholder] Likely Exposure Management data; not confirmed | Not documented |
| Identity Risk Reduction Agent | [Placeholder] Entra identity protection and Conditional Access data; not confirmed | Not documented |

### Optional and extra sources

- **Microsoft Sentinel:** primary workspace only, if the setup setting is on.
- **Purview DLP alerts:** need access granted to the agent identity manually.
- **Third-party data via Sentinel connectors:** [Placeholder] not documented.

### Lookback and retention

[Placeholder] Perception docs don't state how far back agents can look. Agents read through Defender, so each product's own retention likely sets the limit. For example, Defender for Office 365 keeps advanced hunting, incident and Threat Explorer data for 30 days; Sentinel retention is set per workspace. Confirm with Microsoft.

## FAQ

Answers come from Microsoft Learn as of this doc's date; open questions follow.

### Answered

**What license is needed?**
Microsoft 365 E5 or E7, plus pay-as-you-go billing for usage.

**Who can set it up?**
An Entra Security Administrator. No billing permissions are needed.

**After setup, what role does a user need?**
Security Reader to start sessions and see manually started ones. Seeing automatically triggered sessions needs the same unified RBAC permissions as the agent. Security Administrator is only for setup and agent configuration.

**Is unified RBAC an Entra role or a Defender thing?**
A Defender portal permission model. Roles are built in Defender and assigned to Entra users and groups. Activating it needs Entra Security Administrator.

**Is unified RBAC required?**
Yes. Agents only read workloads where it is active; at least one is needed to finish setup.

**Is Microsoft Sentinel required?**
No. Agents read the primary Sentinel workspace only if that setup setting is on.

**Is Security Copilot required?**
Not as a separate purchase. Perception uses its geography if a workspace exists.

**What identities does it create?**
One Entra Agent ID and one agent user per agent, plus a custom unified RBAC role. Policies that block agent identities break the agents.

**Can agents see all my devices?**
Only if "Allow agents to access all device groups" is on; otherwise ungrouped devices only. The Triage Agent identity also needs adding to an Entra group for each device group.

**Can I create my own playbooks?**
No. Playbooks are predefined by Microsoft. You control which agents are on, their identity and permissions, and which alert types trigger them.

**Is there a threat hunting agent?**
No. The closest are the Attack Investigation and Detection Authoring agents.

**Does the Triage Agent replace the Phishing Triage Agent?**
Yes, keeping its history and settings. Only one can be active. Removing the Triage Agent without switching back loses session history.

**Do agents act on their own?**
They pause for approval before high-impact actions. The Triage Agent auto-closes false positives when automatic triggering is on.

**Where is data stored?**
In the geography nearest the tenant, or the Security Copilot geography. EU-stored data is processed in the EU.

### Open questions

- [ ] How far back can agents look (7, 30 days or more)? Likely bounded by each Defender product's retention; not confirmed.
- [ ] What does pay-as-you-go cost, and how is usage measured?
- [ ] Which data sources do the Threat Intelligence, Attack Investigation and Detection Authoring agents read?
- [ ] Does identity alert triage also need Entra ID P2? (Seen in a third-party summary, not in Microsoft docs.)
- [ ] Which threat intelligence feeds does the Threat Intelligence Agent use, and can third-party TI be added?
- [ ] Is the E5 Security add-on enough, or must it be full Microsoft 365 E5?
- [ ] Can agents use third-party data brought in through Sentinel connectors?
- [ ] Which roles does the Recon Agent need, and what Azure scope does it scan?
- [ ] Are agent actions logged to Purview audit for every agent, or only the Triage Agent?

## Using your own tooling (Claude Code)

With access to the backend logs, much of this investigation work can be done with Claude Code instead of, or alongside, Perception.

- **Pull the data:** Defender advanced hunting API, Microsoft Sentinel (KQL), or raw log exports.
- **What Claude Code can do:** write and run KQL or Python, correlate events across sources, build timelines, and draft findings.
- **What you take on:** your own playbooks, permissions and approval steps, plus careful handling of customer data.
- **Calling Perception directly:** the setup docs list an API and an MCP server among Perception's experiences, so Claude Code could call Perception rather than replace it. Third-party coverage describes the API and MCP integrations as preview. [Placeholder] Endpoint details and authentication not yet documented here.

## References

### Microsoft Learn: Perception

- [What is Perception?](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-overview)
- [Key concepts in Perception](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-concepts)
- [Get started with Microsoft Perception](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-get-started)
- [Agent categories in Perception](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-agent-categories)
- [Permissions and access in Microsoft Perception](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-permissions)
- [Work with agents](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-agents)
- [Work with playbooks](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-playbooks)
- [Interact with Perception using chat](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-chat)
- [View and manage sessions](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-sessions)
- [Approve, reject, or stop agentic work](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-supervise-work)
- [Manage Perception costs](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-manage-costs)
- [Red team agent considerations](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-red-agent-considerations)

### Microsoft Learn: individual agents

- [Triage Agent](https://learn.microsoft.com/en-us/security/agentic-security/triage-agent)
- [Threat Intelligence Agent](https://learn.microsoft.com/en-us/security/agentic-security/threat-intelligence-agent)
- [Attack Investigation Agent](https://learn.microsoft.com/en-us/security/agentic-security/attack-investigation-agent)
- [Detection Authoring Agent](https://learn.microsoft.com/en-us/security/agentic-security/detection-authoring-agent)
- [Recon Agent](https://learn.microsoft.com/en-us/security/agentic-security/recon-agent) and [Recon Agent setup](https://learn.microsoft.com/en-us/security/agentic-security/recon-agent-setup)
- [Web App Pen Test Agent setup (preview)](https://learn.microsoft.com/en-us/security/agentic-security/web-app-pen-test-agent-setup)
- [Posture Prioritization Agent](https://learn.microsoft.com/en-us/security/agentic-security/posture-prioritization-agent)
- [Identity Risk Reduction Agent](https://learn.microsoft.com/en-us/security/agentic-security/identity-risk-reduction-agent)

### Microsoft Learn: Defender and Entra

- [Microsoft Defender unified RBAC](https://learn.microsoft.com/en-us/defender-xdr/manage-rbac)
- [Activate Microsoft Defender unified RBAC](https://learn.microsoft.com/en-us/defender-xdr/activate-defender-rbac)
- [List role assignments, Defender provider (Microsoft Graph beta)](https://learn.microsoft.com/en-us/graph/api/rbacapplicationmultiple-list-roleassignments)
- [Roles across Microsoft services, including Defender](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/m365-workload-docs)
- [Defender for Office 365 data retention](https://learn.microsoft.com/el-gr/defender-office-365/mdo-data-retention)
- [What are agent identities? (Entra)](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id)
- [Manage agent identities in your organization (Entra)](https://learn.microsoft.com/en-us/entra/agent-id/manage-agent-identities-admin)

### Microsoft product pages and blogs

- [Microsoft Perception product page](https://www.microsoft.com/en-us/security/business/microsoft-perception-agentic-system), which covers pricing: pay-as-you-go or AI Flex Plan, counts toward MACC
- [Security for the agentic era, powered by Microsoft Perception (Security Blog)](https://aka.ms/Securityblog_Ignite26)
- [Microsoft Ignite 2026 news hub](https://news.microsoft.com/events/ignite/2026/)
- [Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)

### Videos

- [Microsoft Security YouTube channel](https://www.youtube.com/microsoftsecurity): "Introducing Project Perception", "Microsoft Perception: From findings to fixes", "Microsoft Perception: Investigate faster"
- [Ignite 2026 keynote (Microsoft YouTube)](https://www.youtube.com/@Microsoft): Perception demo at 2:07:30
- [Microsoft Perception is now available (Short)](https://www.youtube.com/shorts/tLnK5_jR01g)
- [Perception and ISOC in Defender (Short)](https://www.youtube.com/shorts/DeX-Pfo5hZM)
- [Ignite 2026 security news: Perception (Short)](https://www.youtube.com/shorts/B7jnkS_23xE)
- [Microsoft Perception Explained: Red, Blue and Green AI Agents (MS Cloud Bros)](https://www.youtube.com/watch?v=1Kxu9k95Cto)
- [Placeholder] Ignite 2026 breakout session BRK318 recording

### Third-party coverage

- [Microsoft Takes Perception Agentic Security Platform Out of Preview (SecurityWeek)](https://securityweek.com/microsoft-takes-perception-agentic-security-platform-out-of-preview)
- [Microsoft Perception explained (MS Cloud Bros blog)](https://mscloudbros.com/2026/11/19/microsoft-perception-explained-red-blue-and-green-ai-agents-for-your-soc)
- [Microsoft Perception AI agents in the SOC explained (ITNEXT)](https://itnext.io/microsoft-perception-ai-agents-soc-explained-50219581d5b0)
- [Project Perception announcement and how to implement it right (Forrester)](https://www.forrester.com/blogs/microsofts-project-perception-announcement-and-how-to-implement-it-right/)
