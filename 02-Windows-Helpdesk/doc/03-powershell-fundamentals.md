# PowerShell Fundamentals 

PowerShell is a cross-platform command-line shell and scripting language that is primarily used for task automation. 

It allows administrators to perform various tasks such as investigating and managing local user accounts, which includes:
- Creating, deleting, disabling and enabling accounts.
- Retrieving account information and inspecting properties.


PowerShell also supports **pipelines**, where objects are passed between commands, allowing further filtering and processing to access specific properties and methods.

I've used PowerShell specifically in my home lab to create local user accounts and inspect their security identifiers (SIDs). 

## Cmdlets and Naming Conventions

A **Cmdlet** is a PowerShell command that allows for specific operations. 

PowerShell cmdlet follows a **Verb-Noun** naming convention, where `Verb` represents the function of the operation and the `Noun` is the specified object or resource.

I found this naming convention particularly useful when encountering unfamiliar cmdlets, as recognising verbs such as Get or New helped me predict their purpose.

These are some of the cmdlets that I have personally used 
| Cmdlet | Purpose | How I used it |
|---|---|---|
| `Get-LocalUser` | Retrieves the local user accounts | I've used it to verify local user accounts that I have created, enabled or disabled. |
| `Where-Object` | Filters objects based on specific conditions | Used to retrieve specific account by account name. |
| `Select-Object` | Selects specific properties from objects | Used to filter objects information to display only needed properties. |
| `Get-Process` | Retrieves the system processes | Used to investigate accumulated CPU time|  
| `Get-Service` | Retrieves the system services | Used to investigate service status and available properties. |
| `Format-List` | Fully displays object properties | I used this to display the complete `PasswordLastSet` timestamp after it was cut in the default table output. 

## Objects, Properties and Methods 

In PowerShell, **objects** are the structured representation of something. 

**Properties** are the characteristics of an object and **methods** are the operations of an object.

An example of an object in my home lab is the local user account `lab.finance02`. After creating the account, I used `Get-LocalUser` to retrieve the user object and inspect its properties, including `Name`, `Description`, `Enabled` and `SID`.

Another useful command I had learned about was `Get-Member`. This listed out all the possible properties and methods I could use, which was useful when trying to discover the unfamiliar cmdlet such as `Get-LocalUser`. 

Here is what we would see when trying to discover an unfamiliar cmdlet's properties:
```powershell
Get-LocalUser | Get-Member -MemberType Property
```

```
Name                   MemberType Definition
----                   ---------- ----------
AccountExpires         Property   System.Nullable[datetime] AccountExpires {get;set;}
Description            Property   string Description {get;set;}
Enabled                Property   bool Enabled {get;set;}
FullName               Property   string FullName {get;set;}
LastLogon              Property   System.Nullable[datetime] LastLogon {get;set;}
Name                   Property   string Name {get;set;}
ObjectClass            Property   string ObjectClass {get;set;}
PasswordChangeableDate Property   System.Nullable[datetime] PasswordChangeableDate {get;set;}
PasswordExpires        Property   System.Nullable[datetime] PasswordExpires {get;set;}
PasswordLastSet        Property   System.Nullable[datetime] PasswordLastSet {get;set;}
PasswordRequired       Property   bool PasswordRequired {get;set;}
PrincipalSource        Property   System.Nullable[Microsoft.PowerShell.Commands.PrincipalSource] PrincipalSour...
SID                    Property   System.Security.Principal.SecurityIdentifier SID {get;set;}
UserMayChangePassword  Property   bool UserMayChangePassword {get;set;}
```

Another concept I came across during my study is the **member-access operators(.)**, which allow me to access a specific property or method of an object.

During my home lab experiment, I used the following command to store a local user account's SID for future comparison.
`$OldSID = (Get-LocalUser -Name "lab.finance02").SID.Value`

The dot operators `.SID` and `.Value`, specifically enabled me to access the security identifier object and the string representation of the SID object. 

This was useful for me as I was able to store the current SID of the account for evidence and comparison. I wanted to investigate how Windows handles security identifiers and whether they remain the same when recreating an account with the same username and password.

### Properties vs Methods
In order to understand the differences between properties and methods I carried out a practical experiment to visually understand. 
First I investigated the command `Get-LocalUser -Name "lab.finance02"`

Outputting:]
```
Name          Enabled Description
----          ------- -----------
lab.finance02 True    Project Superman - Finance test account
```
Displaying properties such as `name` , `enabled`, `description`. 

Then with the use of member-access operator, I defined `name` only `(Get-LocalUser -Name "lab.finance02").Name`

Outputting: 
`lab.finance02`
Here we can see that the output displayed only the name property of the object. 

When adding a method `ToUpper()`, which returns the string as an uppercase version without changing the actual username. 
`(Get-LocalUser -Name "lab.finance02").Name.ToUpper()`

The outputted display: 

`LAB.FINANCE02`
This experiment demonstrated that accessing a property retrieves its value, while calling a method performs an operation. In this instance, ToUpper() returned an uppercase version of the string without modifying the original username.

I proceeded to run `(Get-LocalUser -Name "lab.finance02").Name` displaying `lab.finance02`, verifying the original username remained unchanged 

## Pipelines and Filtering 

A **PowerShell pipeline** allows for multiple commands to work together by passing the output objects of one command as input to the next command. 
The `|` operator connects commands within a pipeline. 
 
PowerShell pipelines pass structured objects between cmdlets, allowing subsequent commands to access their properties and methods, while traditional Linux shell pipelines pass streams of bytes, commonly text.

For system administrators, passing structured objects enables the access of specific properties directly. We can filter accounts based on the specific properties which can reduce manual investigation and produce consistent results. 

### Filtering Objects with Where-Object

In my home lab, I investigated local user accounts to identify which accounts were disabled.

**The command I used** 
```powershell
Get-LocalUser | Where-Object { $_.Enabled -eq $false }
````

`Where-Object` will retrieve all the objects provided by previous cmdlet in the pipeline, `Get-LocalUser`, that satisfy the conditions inside.

`$_` represents the current object that is being processed 

`.Enabled` accesses the specific property of enabled status in the objects 

`-eq` performs an "equal to` comparison

`$false` is the boolean value representing false.

The usage of filtering objects with **Where-Object** allows system administrators to retrieve accounts that are disabled, which is beneficial when investigating whether an account has successfully been disabled or listing out all the accounts that are currently disabled 

### Comparison Operators

Comparison operators compare two values to determine whether a specified condition is satisfied. When used with Where-Object, they allow administrators to filter objects based on their property values.

| Operator | Meaning | 
|---|---|
| -eq | equal to |
| -ne | not equal to |
| -gt | Greater than |
| -ge | Greater than or equal to |
| -lt | less than |
| -le | less than or equal to |

During my home lab investigation, I wanted to identify all the processes that had an accumulated  CPU time greater than 60 seconds. 
I used the following command for my investigation: 
```powershell
Get-Process | Where-Object { $_.CPU -gt 60 } | Select-Object Name, Id, CPU
```
This command pipeline retrieves process objects and passes them to `Where-Object` in which the condition only allows objects that have an accumulated CPU time of greater than 60 seconds. The subsequent cmdlet `Select-Object` then selects the object's properties `Name`, `Id`, and `CPU` to be displayed. 

**Accumulated CPU time** is the total processor time consumed by a process 

**Accumulated CPU time** takes into account the multiple threads the process has when calculating, which can explain processes that have been open for 100 seconds but have accumulated CPU time of 200.

**CPU utilisation** is the portion of available processing capacity in percentage. 

When troubleshooting performance issue, investigating the **accumulated CPU time** only takes into account the total time the process has consumed the processor.
A process with high accumulated CPU time may currently have very low CPU utilisation. We can use the `Task Manager - Process - CPU` to investigate specific instances that is utilising the CPU heavily to determine a possible factor causing the performance issue 

## Selecting Properties and Formatting Output

| Cmdlet | Purpose | How it works |
|---|---|---|
| Select-Object | Filters to display specific defined properties of an object | Creates new objects containing the selected properties |
| Format-List | creates formatting instruction objects | Produces formatting instructions that determine how information is presented |

**Pipeline ordering** establishes the sequence the original object passes through. This is important when trying to retrieve specific information, for example, `Format-List` retrieves the objects from preceding commands and produces format instruction object with the objects properties, telling them how to be displayed. This should come at the end of a pipeline to ensure the original object filters through, retrieving the necessary information before being formatted. 

During my investigation with a local account I had created, I tried to verify the existence of my account and display the `Name`, `Enabled`, `ID`, and `PasswordLastSet` using :

```PowerShell
Get-LocalUser -Name "lab.finance01" | Select-Object Name, Enabled, SID, PasswordLastSet
```

The output, `PasswordLastSet` timestamp, had experienced truncation due to limited terminal width, however the underlying property value had remained unaffected.

```PowerShell
Get-LocalUser -Name "lab.finance02" |
Select-Object Name, FullName, Enabled, SID, PasswordLastSet |
Format-List
```

`Format-List` creates formatting instruction objects with the outputted object properties, resolving the issue of the terminal width truncating the property value. 

## Variables, Parameters and Arguments

### Variables and Assignment Operators

**Variables** store values of different data types in a named location. Values are assigned to a variable using the assignment operator **=**, which assigns the result of the expression on its right. Administrators can use variables to store information that may be necessary for comparison, evidence or use in future expressions. 

For example, while creating my local user account, `"lab.finance02"` I had stored their password using:

```powershell
$Password = Read-Host ""Enter Finance test password" -AsSecureString
```

In this command the users input is retrieved by `Read-Host`, displaying the string to "Enter Password", and is masked and stored as a secure string in the variable, `$Password`. 

### Parameters and Arguments

A **parameter** specifies an input or option that a command accepts, while an **argument** is the value supplied to the parameter.

In the command to create a local user account:
```powershell
New-LocalUser -Name "lab.finance02" -FullName "Finance Test User" -Description "Project Superman - Finance test account" -Password $Password
```
An example of a parameter is `-Password` and the argument is `$Password`.
Here we can see the argument we provided is a variable, previously made. 

The variable contains the `SecureString` obejct of the password we had the user input and satisfies the parameter validation so we are able to use it. 

**Switch parameters** are parameters that we are able to use that dont need an argument to produce a behaviour, such as `-AsSecureString`. 

### Parameter Validation

**Parameter validation** is the process of checking whether the current inputted argument satisfies the predefined requirements. 

Failure to meet the requirement will result in an error. 

I came across this issue during my local account creation, where the error message stated that my argument for the `-Description` parameter exceeded the **maximum length of 48 characters**.

I resolved this by shortening my description to meet the requirements. After executing the command again, I received no further error messages and proceeded to verify the existence of my account using `Get-LocalUser`.
