1. Password spray (AADSTS50126).
2. Consent phishing (Consent to application).
3. Mailbox access (MailItemsAccessed).
4. The attacker's app (the Graph GUID).
5. What its token could do (Microsoft.KeyVault/vaults/secrets/getSecret/action).
6. Key Vault secret theft (getSecret).


| mv-expand Type = bag_keys(NewThings) to typeof(string)
| mv-expand Value = NewThings[Type] to typeof(string)
| project userPrincipalName, Type, Value, FirstNew
