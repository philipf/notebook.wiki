# Azure Functions

## Access a key vault with a user-assigned Managed Identity
```C#
var managedIdentityId = "<guid Id of MID">;

var azureServiceTokenProvider = new AzureServiceTokenProvider("RunAs=App;AppId={managedIdentityId}");
var keyVaultClient = new KeyVaultClient(new KeyVaultClient.AuthenticationCallback(azureServiceTokenProvider.KeyVaultTokenCallback));
```
