# Azure Functions

## Access a key vault with a user-assigned Managed Identity
```C#
var managedIdentityId = "<guid Id of MID">;

var tokenProvider = new AzureServiceTokenProvider("RunAs=App;AppId={managedIdentityId}");
var kvc = new KeyVaultClient(new KeyVaultClient.AuthenticationCallback(tokenProvider.KeyVaultTokenCallback));
```
