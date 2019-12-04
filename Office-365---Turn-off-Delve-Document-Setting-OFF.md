##### This is a continuation of the following article that was posted by "Anupam Shrivastava".
##### Article: https://www.anupams.net/disable-delve-for-selected-users-using-powershell-ms-flow/

# What is the problem?
Customers are concerned that the documents being displayed should not be there.
Mark Kashman - Senior Product Manager on the SharePoint team explains the security and privacy of Delve and the intelligent experiences in Office 365 [here](https://techcommunity.microsoft.com/t5/Microsoft-Search/Understanding-security-and-privacy-of-Delve-and-intelligent/m-p/41452).

After reading about Delve and how it works, if you still don't like what it does there are solutions to mitigate the concern. 

### Benefits
-Disable specific users.
-Ability to set disabled true or false on the SharePoint List. 

### Cons
-Dependable on SharePoint (If it gets renamed, removed, it will cause interruptions)  
-Maintaining SharePoint List

## The first solution:
This is a continuation of the [Article] (https://www.anupams.net/disable-delve-for-selected-users-using-powershell-ms-flow/)that I listed which uses Flow and a SharePoint List. This is a great solution if you are looking to disable the Delve setting for specific users. But what if you want to run it against all your AD users?

## That is where the second solution comes in:
This uses the same concept as the first solution but instead of using a SharePoint list, we Graph Azure AD to loop through the collection of AD users. OR if we want to target specific users we can create an O365 group and use that instead. I think this solution is best for someone that wants to turn off completely the setting and not worry about depending on other things.

### Benefits
-Disable specific users
-Disable all users. 
-Not dependable on SharePoint (If opted for Office 365 Group). 

### Cons
Can't think of any. 

 
