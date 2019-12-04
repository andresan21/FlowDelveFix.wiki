##### This is a continuation of the following article that was posted by "Anupam Shrivastava".
##### Article: https://www.anupams.net/disable-delve-for-selected-users-using-powershell-ms-flow/
**Read Anumpam's article first as it contains all the instructions on setting it up from the ground up**

# What is the problem?
Customers are concerned that the documents being displayed should not be there.
Mark Kashman - Senior Product Manager on the SharePoint team explains the security and privacy of Delve and the intelligent experiences in Office 365 [here](https://techcommunity.microsoft.com/t5/Microsoft-Search/Understanding-security-and-privacy-of-Delve-and-intelligent/m-p/41452).

After reading about Delve and how it works, if you still don't like what it does there are solutions to mitigate the concern. 

## The first solution:
This is a continuation of the [Article](https://www.anupams.net/disable-delve-for-selected-users-using-powershell-ms-flow/) that I listed which uses manual trigger Flow and a SharePoint List. This is a great solution if you are looking to disable the Delve setting for specific users. But what if you want to run it against all your AD users?

### Benefits
-Disable specific users.
-Ability to set disabled true or false on the SharePoint List. 

### Cons
-Dependable on SharePoint (If it gets renamed, removed, it will cause interruptions)  
-Maintaining SharePoint List
-Manual Trigger


## That is where the second solution comes in:
This uses the same concept as the first solution but instead of using a manual trigger we use a recurrence action and instead of a SharePoint list, we Graph Azure AD to loop through the collection of AD users. OR if we want to target specific users we can create an O365 group and use that instead. I think this solution is best for someone that wants to turn off completely the setting and not worry about depending on other things.

### Benefits
-Disable specific users
-Disable all users. 
-Automatically runs every 60 seconds (or whatever is set)
-Not dependable on SharePoint (If opted for Office 365 Group). 

### Cons
Can't think of any. 

In order to get access to the AD user properties and the O365 members, you will need to add an additional API permission "Access Azure Service Management as organization users (preview)" and give it delegated access then grant admin consent. 

(Make sure that the query has Group.ReadAll and Group.ReadWriteAll permissions)
To get the O365 group ID there were many ways to get it and out of all of them, I think this way was the easiest. 
Visit: https://developer.microsoft.com/en-us/graph/graph-explorer# and run a query with "https://graph.microsoft.com/v1.0/groups". This will give you a list of groups on the tenant. From here simply find the group and locate the id property from the JSON object. You should be left with something like this:

"https://graph.microsoft.com/v1.0/groups/a85af997-8048-4a2d-9fb7-caea0a3d09a8/members"
(This will be used on the flow to get our members of the group)

As the last step download the template I have provided [here](https://github.com/andresan21/FlowDelveFix/blob/master/DisableDelveUsers.zip) then import into your tenant and fill out all the variables required such as TenantID, ClientID, ClientSecret and if you are using a SharePoint list type in the correct URL for the SharePoint connection and list address. Keep in mind that this example contains multiple ways to achieve the same outcome, delete the steps that are not needed for your outcome.

[Download Flow Template](https://github.com/andresan21/FlowDelveFix/raw/master/DisableDelveUsers.zip)

##  Flow process:
![](https://raw.githubusercontent.com/andresan21/FlowDelveFix/master/Flow.png)

## SP List settings:
![](https://raw.githubusercontent.com/andresan21/FlowDelveFix/master/SP%20List.png)