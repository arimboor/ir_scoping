# Containment playbook: hybrid (AD and Entra)

Dec 12, 2026 · @joe

## How to use

Use this when AD is connected to Entra (Entra Connect or Cloud Sync, AD FS, pass-through auth, Seamless SSO, hybrid joined devices) or when Arc links on-prem servers to Azure. It sits between the on-prem and cloud playbooks: on-prem steps are spoken only, cloud and hybrid steps have commands and links. Check commands and links before sending.

## Order of operations: say this first

1. "We contain both sides at the same time, so the attacker can't use one side to get back into the other."
2. "If the attacker had domain admin, we assume they can reach the cloud through sync, federation or Seamless SSO; and if they had Global Admin, they can reach on-prem through password writeback, Intune or Arc."
3. "On-prem resets come before cloud session revokes for synced users, so the new passwords sync before we kick sessions."
4. "We secure the hybrid servers (Entra Connect, AD FS, pass-through agents) as tier 0 before resetting credentials, or the attacker just captures the new ones."

| Step | On-prem | Cloud |
| --- | --- | --- |
| 1 | Isolate hybrid servers (Entra Connect, AD FS, PTA agents) after collecting evidence | Export sign-in, audit and Activity logs |
| 2 | Disable compromised AD accounts | Disable cloud-only compromised accounts and service principals |
| 3 | Reset krbtgt twice and tier 0 credentials if AD was compromised | Remove persistence: credentials on apps, federation changes, rogue PTA agents |
| 4 | Reset synced users' passwords in AD and let them sync | Revoke Entra sessions for those users once the new passwords have synced |
| 5 | Rotate AD FS certificates and the Seamless SSO key | Rotate Azure keys and secrets |
| 6 | Watch DCs and hybrid servers | Watch sign-ins and audit logs |

## Entra Connect or Cloud Sync server compromised

**Immediate**

- Isolate the server after collecting memory, disk and logs; treat it as tier 0.
- Treat AD as compromised, because the sync account can replicate password hashes; follow the on-prem domain admin steps.

**Short term**

- Rebuild Entra Connect on a clean server, which recreates the sync accounts; check Entra audit for changes the sync account made outside normal sync.
- Disable password writeback temporarily if an attacker might use it from the cloud.

[Entra Connect accounts and permissions](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-accounts-permissions)

**What survives:** password hashes already replicated; cloud changes the sync account made.

## AD FS server compromised or Golden SAML suspected

**Immediate**

- Isolate the AD FS servers; revoke Entra sessions for federated users, especially admins.

```powershell
Get-MgUser -All -Filter "onPremisesSyncEnabled eq true" | ForEach-Object { Revoke-MgUserSignInSession -UserId $_.Id }
```

**Short term**

- Rotate the token-signing and token-decrypting certificates twice, so the stolen one is fully gone, and update the federation trust in Entra.

```powershell
Update-AdfsCertificate -CertificateType Token-Signing -Urgent
Update-AdfsCertificate -CertificateType Token-Decrypting -Urgent
```

[Manage AD FS token-signing and token-decrypting certificates](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/configure-ts-td-certs-ad-fs)

- Check Entra for federation or domain changes and revert them.

```powershell
Get-MgDomainFederationConfiguration -DomainId <domain>
```

**Long term**

- Consider moving from AD FS to password hash sync or pass-through auth to remove the federation trust.

**What survives:** forged tokens until the signing certificate is replaced and sessions revoked.

## Pass-through authentication agent compromised or rogue agent registered

**Immediate**

- Remove unknown agents in the Entra admin center (Entra Connect, pass-through authentication); isolate the agent server.

**Short term**

- Rebuild the agent server; reset passwords for users who signed in through it during the window.

## Seamless SSO key exposed

**Immediate and short term**

- Roll over the Kerberos decryption key of the AZUREADSSOACC computer account (twice if compromise is confirmed), or disable Seamless SSO if it isn't needed.

```powershell
Import-Module .\AzureADSSO.psd1
New-AzureADSSOAuthenticationContext
Update-AzureADSSOForest -OnPremCredentials (Get-Credential)
```

[Seamless SSO frequently asked questions (key rollover)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sso-faq)

## Synced admin or soft and hard match takeover

**Immediate**

- Reset the account in AD, let it sync, then revoke Entra sessions.

**Short term**

- Move cloud admin roles to cloud-only accounts; block soft and hard matching for admin accounts.

```powershell
Update-MgDirectoryOnPremiseSynchronization -OnPremisesDirectorySynchronizationId <id> -Features @{ BlockSoftMatchEnabled = $true; BlockCloudObjectTakeoverThroughHardMatchEnabled = $true }
```

## Cloud admin reaching on-prem (writeback, Intune, Arc)

**Immediate**

- Revoke the cloud admin's sessions and remove roles (cloud playbook).
- Check for password writeback resets on DCs, Intune scripts pushed to devices, and Arc Run Command on servers.

**Short term**

- Remove malicious Intune scripts and configuration profiles; restrict Arc extensions with an allowlist (cloud playbook, Arc section).

## Primary refresh token theft from a hybrid joined device

**Immediate**

- Isolate the device; revoke the user's Entra sessions; disable the device object in Entra.

```powershell
Update-MgDevice -DeviceId <deviceObjectId> -AccountEnabled:$false
```

**Short term**

- Reimage the device and re-join it; reset the user's password.

## Long-term hardening checklist

- [ ] Entra Connect, AD FS and PTA servers managed as tier 0 (same protection as domain controllers)
- [ ] Cloud admin roles held only by cloud-only accounts, never synced accounts
- [ ] Soft and hard match blocked for admin accounts
- [ ] Password hash sync turned on even with federation, as a fallback and for leaked credential detection
- [ ] Plan to retire AD FS where possible
- [ ] Seamless SSO key rolled over regularly, or Seamless SSO turned off if not needed
- [ ] Password writeback scoped and monitored
- [ ] Arc extensions limited by allowlist; Arc roles scoped tightly
- [ ] Defender for Identity covering Entra Connect and AD FS servers
