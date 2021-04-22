# Azure Functions

### Access a key vault with a user-assigned Managed Identity
```C#
var managedIdentityId = "<guid Id of MID">;

var tokenProvider = new AzureServiceTokenProvider("RunAs=App;AppId={managedIdentityId}");
var kvc = new KeyVaultClient(new KeyVaultClient.AuthenticationCallback(tokenProvider.KeyVaultTokenCallback));
```
### Service Bus with Managed Identity

Order of credential usage:

https://github.com/Azure/azure-sdk-for-net/blob/master/sdk/identity/Azure.Identity/README.md#defaultazurecredential


```
Endpoint=sb://sb-sandpit-dev.servicebus.windows.net/;Authentication=Managed Identity;
```

### Get Token from AZ CLI

```bash
az account get-access-token --resource https://vault.azure.net
```

See resource endpoints here:

https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/services-support-managed-identities



### Azure SQL

List available service objectives

```
az sql db list-editions -l australiaeast -o table
```


### Debug .NET Core WebApp
`ASPNETCORE_DETAILEDERRORS = true`


### Kudu
Too many files
`window.localStorage['maxViewItems'] = 1000`