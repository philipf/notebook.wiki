Login using device login with browser
```cmd
Connect-AzAccount
```
or in one go
```
Connect-AzAccount -Tenant $TenancyId -Subscription $Subscription
```

List all Azure subscriptions to be used by `Set-AzContext`
```cmd
Get-AzSubscription
```

Set Azure subscription
```cmd
Set-AzContext -Subscription <ID or "subscription name">
```