# Event Viewer 

Event viewer is an application that allows IT technicians to review logs that have been recorded, it helps with investigating issues that may have occurred, giving detailed information on services and applications that have occurred. 

## Windows Event Logs 
The viewer includes:
main logs such as `Windows Logs` and `Applications and Services Logs`
where we can find their respective sub categories which may include `System`, `Setup`, or `Windows PowerShell` events. 

**Event severity levels** ranging from `Critical` - `Information` show urgent or detailed the log is. 
**Source** represents what service, application, or driver the log is recorded from. This helps identify what created the specific event log. 
**Event ID** is the code which describes the system, application occurrences that have taken place such as a crash, along with their source. 

| Event ID | Source | Meaning |
| --- | --- | --- |
| 10010 |	DistributedCOM | A COM server failed to register within the required timeout
| 7022 | Service Control Manager | A Windows service did not respond during startup
| 41 | Kernel-Power | Windows detected that the previous shutdown was not clean
| 6008 | EventLog | The previous shutdown was unexpected
| 1074 | User32 | A user or process initiated a shutdown or restart
| 42 | Kernel-Power | Windows is entering sleep
|107 | Kernel-Power | Windows has resumed from sleep
| 1 | Power-Troubleshooter | Windows has resumed from a low-power state and recorded wake information

## Filtering and Investigating 

Using the `Filter Current Log`, found in the right section under `Actions`, I filtered through the log files to investigate specific event logs, filtering with `Logged`, `Event level` and `Event ID` numbers. 
I have also used the sub category `Date and Time` to identify specific logs that I needed to investigate from certain timeframes, as well as comparing the event messages. 

I have applied what I've learned in a practical investigation, documented here: [Windows Troubleshooting Investigation](../troubleshooting.md).

## Creating Custom Views 

As a IT Technicians when investigating for specific logs, in a mountain of event logs, the use of `Custom Views` can help filter through the rubble. 
Using the action, `Create Custom View`, I filtered through to :

`Logged: Last 24 hours`

`Event level: Critical, Error`

`By log Event logs: Windows Logs/ System`

This filter differs from a temporary one as we can go back to the specific configured filter in the future without having to reconfigure it or having it be reset once application is closed. 

## Investigating Windows Services 

The above configuration filters the event logs to only showing level critical or error in the last 24 hours, specifically in the windows system logs. 

Through this I identified a log `Event 7022, Service Control Manager, 08/12/2026 18:32:07` that had a description stating:
<The Update Orchestrator Service service did not respond on starting. 

Using the run terminal command, `services.msc`, where the local services are displayed, I investigated the `Update Orchestrator Service`. I concluded that the service's "Startup Type" was "Automatic(default)" and that it was currently running. 
I also used the terminal powershell to determine the current status of the service
```
Get-Service -Name Usosvc
```
Which displayed
```
Status   Name               DisplayName
------   ----               -----------
Running  Usosvc             Update Orchestrator Service
```
This shows that the service is indeed currently running.
**The findings of my investigation** conclude that the service was not responding during start up at ` 08/12/2026 18:32:07`, resulting in the log and is currently working as of the time of writing this document. 
Although, I cannot conclude the reason of this event, a further investigation will need to take place to determine the cause and whether the issue occurs again in the future. 


