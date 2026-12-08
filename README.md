1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).




| extend ResourceGroup = extract(@"(?i)/resourceGroups/([^/]+)", 1, resourceUri)
| extend ResourceName = tostring(split(resourceUri, "/")[-1])
| project resourceUri, ResourceGroup, ResourceName
| take 10
