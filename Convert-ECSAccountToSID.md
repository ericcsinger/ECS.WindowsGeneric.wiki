# Introduction:
As the name implies, Convert-ECSAccountToSID is a function that takes the friendly name of an account, and retrieves the SID.  The primary reason I wrote this function, was in support of my ECS.LocalGPO modules.  There are several cases where I need to convert an account to SID and vice versa.  

# Parameters:

## AccountName:
This parameter can be in the format of the following.
* Name
* Domain\Name
* Name@domain.com

This parameter will also work for local account resolution, so long as it's fully qualified.  Should you not fully qualify the account name, if the same name exists in both Active Directory and the local account, Active Directory will be retrieved by default.

This parameter support pipeline input as well as multi-value objects.

# Examples:

This is an example of converting a single account.

```Powershell
Convert-ECSAccountToSID -AccountName "AccountName"

Convert-ECSAccountToSID -AccountName "Domain\AccountName"

Convert-ECSAccountToSID -AccountName "AccountName@Domain.com"
```    

This example uses an array of objects

```Powershell
$AllAccounts = Get-content c:\AllAccounts.txt

Convert-ECSAccountToSID -AccountName $AllAccounts
```

This example uses is from a pipeline

```Powershell
Get-content c:\AllAccounts.txt | Convert-ECSAccountToSID
```

# Error handling:
As of 1.1.0, failed lookup will result in the function throwing a terminating error.

Rather than throwing on a failed lookup, I'll simply write an error to the shell and update the attempted lookup values with the following string "Account lookup failed".  In the future I may update the error handling to throw instead of simply writing an error.  I did this so that anylooks you're doing can continue.