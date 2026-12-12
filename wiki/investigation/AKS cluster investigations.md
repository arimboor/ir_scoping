# AKS cluster investigations

Dec 12, 2026 · @joe

## AKS layers

| Layer | What lives there | Logged in |
| --- | --- | --- |
| Azure control plane (ARM) | Cluster, node pools, credentials, networking, identities | Activity Log |
| Kubernetes API (control plane) | Pods, deployments, secrets, service accounts, RBAC, exec | `kube-audit` and `kube-audit-admin` resource logs |
| Nodes | VM scale set instances running kubelet and containers | Node OS logs, MDE or Defender for Containers sensor, scale set ARM events |
| Workloads | Containers and apps | Container logs (`ContainerLogV2`), app logs |
| Identities | Cluster identity, kubelet identity, workload identity, pod service accounts | Entra managed identity sign-ins, ARM calls by those identities |

## Evidence sources

| Source | What it shows | Notes |
| --- | --- | --- |
| ARM Activity Log | listClusterAdminCredential, listClusterUserCredential, runCommand, agentPools writes, cluster writes (auth, network, local accounts) | On by default |
| kube-audit / kube-audit-admin | Every Kubernetes API request: user, verb, resource, namespace, source IP, response | Off by default; kube-audit-admin leaves out get and list (cheaper, but misses secret reads) |
| Defender for Containers | Runtime alerts, suspicious API activity, vulnerable images | If enabled |
| Container Insights | Container stdout and stderr, inventory, performance | If enabled |
| Entra sign-ins | Users signing in to the cluster through Entra integration; managed identity sign-ins | Only with Entra-integrated clusters |
| Container registry logs | Image pushes and pulls | ACR resource logs |

## What these logs show and miss

- **Show:** who pulled cluster credentials (ARM); every API action including exec into pods and secret reads (kube-audit); what ran inside containers (runtime alerts, container logs).
- **Miss:** API activity if kube-audit was off; anything inside a container that didn't write logs; direct node access that bypassed the API.

## What you can assume

- **listClusterAdminCredential by an unexpected identity** gives cluster-admin with a static certificate (if local accounts are on), which survives the identity being disabled.
- **`pods/exec` or `pods/attach` by unusual users** is interactive access to containers.
- **Privileged pods, hostPath mounts or hostPID** mean the attacker can reach the node.
- **Secrets read through the API** are credentials to rotate, often including cloud keys and database passwords.
- **Node access exposes the kubelet identity,** which can usually pull images and sometimes reach other Azure resources.

## Attack paths and evidence

| Attack | Evidence to look for |
| --- | --- |
| Admin credential theft through ARM | `Microsoft.ContainerService/managedClusters/listClusterAdminCredential/action` or `listClusterUserCredential/action` from unusual callers; then kube-audit activity from new IPs |
| AKS Run Command | `managedClusters/runCommand/action` in ARM; a short-lived `command-*` pod in kube-audit running kubectl inside the cluster |
| Exposed API server | Cluster write making the API public or removing authorized IP ranges; kube-audit requests from internet IPs |
| Vulnerable or exposed workload | App exploited (for example a web app in a pod); container logs with exploit patterns; Defender runtime alerts for shells in containers |
| Exec into pods | kube-audit `create` on `pods/exec` or `pods/attach` by users or service accounts that don't normally do it |
| Secret harvesting | kube-audit `get` or `list` on `secrets` across namespaces (needs kube-audit, not kube-audit-admin) |
| Privileged pod or node escape | New pods with `privileged: true`, `hostPath: /`, `hostPID`, `hostNetwork`; DaemonSets created in kube-system |
| RBAC escalation | ClusterRoleBinding or RoleBinding created to cluster-admin for a new user or service account |
| Persistence in the cluster | New service accounts with long-lived tokens, CronJobs, DaemonSets, mutating admission webhooks, malicious images in deployments |
| Cloud pivot through identities | Pods using workload identity or the kubelet identity to call ARM, Key Vault or Storage; managed identity sign-ins from the cluster at odd times; IMDS requests from pods |
| Cryptomining | New deployments or node pools (`agentPools/write`) with high CPU; images with miner names; scale-ups |
| Registry abuse | ACR pushes of new images or tags by unusual identities; admin user enabled on the registry |

In a payment or transaction app cluster, also check ingress and app logs for requests that skipped validation, and which service accounts can reach the database or payment secrets.

## Correlation

- **ARM to Kubernetes:** listClusterAdminCredential time and caller IP, then kube-audit requests from the same IP or using the admin certificate (user `masterclient` or `clusterAdmin`).
- **Entra to Kubernetes:** with Entra integration, a user's sign-in to the AKS server app, then kube-audit entries with that user's UPN or object ID.
- **Workload to cloud:** pods using workload identity or the kubelet identity, then managed identity sign-ins and ARM, Key Vault or Storage calls by those identities.
- **Node to cluster:** node processes (MDE, Defender sensor) and scale set events line up with privileged pods.
- **App to data:** in app compromises, ingress and app logs tie to database access and payment or transaction records.

## Blast radius

- **Confirmed:** pods exec'd into, secrets proven read, resources proven created, identities proven used, data proven accessed.
- **Potential:** with cluster-admin, every workload and secret in the cluster; with node access, every pod on that node and the kubelet identity's reach; with workload identities, their Azure roles; the container registry, if push rights were exposed.

## Containment

- **Admin credentials exposed** → rotate cluster certificates (`az aks rotate-certs`); disable local accounts so only Entra auth works.
- **Compromised users or service accounts** → remove their bindings; delete and recreate service account tokens.
- **Malicious workloads** → collect manifests and container images, then delete pods, DaemonSets, CronJobs and webhooks; cordon and replace affected nodes.
- **Secrets read** → rotate every secret and the credentials they hold; move to Key Vault with workload identity.
- **Identities** → reduce roles on the kubelet, cluster and workload identities.
- **Network** → restrict the API server (authorized IPs or private cluster); apply network policies.
- **Registry** → disable the admin user, rotate tokens, review recent pushes.
- **Logging** → turn on kube-audit (not just kube-audit-admin) and Defender for Containers.

## Field reference: kube-audit fields

| Field | What it is | If you see this |
| --- | --- | --- |
| `requestReceivedTimestamp` | Request time | — |
| `user.username`, `user.groups` | Caller | `masterclient` or clusterAdmin certificate use; unknown service accounts |
| `sourceIPs` | Source IP | Internet IPs on a cluster that should be private |
| `verb` | get, list, watch, create, update, patch, delete | create on pods/exec; list on secrets |
| `objectRef.resource`, `subresource`, `namespace`, `name` | Target | secrets, pods/exec, clusterrolebindings, daemonsets in kube-system |
| `responseStatus.code` | Result | 403 bursts: RBAC probing |
| `userAgent` | Client | kubectl from new hosts, custom tools |
| `requestObject` | Submitted manifest (for creates and updates) | privileged, hostPath, hostPID, unexpected images |

## Field reference: ARM operations

| Operation | Meaning |
| --- | --- |
| `Microsoft.ContainerService/managedClusters/listClusterAdminCredential/action` | Admin kubeconfig pulled |
| `Microsoft.ContainerService/managedClusters/listClusterUserCredential/action` | User kubeconfig pulled |
| `Microsoft.ContainerService/managedClusters/runCommand/action` | Command run inside the cluster |
| `Microsoft.ContainerService/managedClusters/write` | Cluster settings: API access, local accounts, identity |
| `Microsoft.ContainerService/managedClusters/agentPools/write` | Node pool created or scaled |
| `Microsoft.ContainerService/managedClusters/rotateClusterCertificates/action` | Certificates rotated |

```kusto
// Secret reads and exec from kube-audit
AzureDiagnostics
| where Category == "kube-audit"
| extend e = parse_json(log_s)
| where (tostring(e.objectRef.resource) == "secrets" and tostring(e.verb) in ("get", "list"))
    or tostring(e.objectRef.subresource) in ("exec", "attach")
| project TimeGenerated, User = tostring(e.user.username), Verb = tostring(e.verb), Resource = tostring(e.objectRef.resource), Sub = tostring(e.objectRef.subresource), Namespace = tostring(e.objectRef.namespace), SourceIPs = tostring(e.sourceIPs)
```
