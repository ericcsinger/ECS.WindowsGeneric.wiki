# Introduction:
As the name implies, Convert-ECSSIDToAccount is a function that takes the a SID, and retrieves the account name.  The primary reason I wrote this function, was in support of my ECS.LocalGPO modules.  There are several cases where I need to convert an SID to an account and vice versa.  

# Parameters:

## SID:
This parameter must be in the format of s-1-5-21-etc.  

This parameter support pipeline input as well as multi-value objects.

This parameter will work for both Active Directory and local PC resolution.


# Examples:

This is an example of converting a single account.

```Powershell
Convert-ECSSIDToAccount -SID "S-1-5-21-3917423434342070-3434343434-65034343434228590"
```

This example uses an array of objects

```Powershell
$AllSIDS = Get-content c:\AllSIDS.txt
Convert-ECSSIDToAccount -SID $AllSIDS
```

This example uses is from a pipeline

```Powershell
Get-content c:\AllSIDS.txt | Convert-ECSSIDToAccount
```

# Error handling:
As of 1.1.0, failed lookup will result in the function throwing a terminating error.

Rather than throwing on a failed lookup, I'll simply write an error to the shell and update the attempted lookup values with the following string "SID lookup failed".  In the future I may update the error handling to throw instead of simply writing an error.  I did this so that anylooks you're doing can continue.