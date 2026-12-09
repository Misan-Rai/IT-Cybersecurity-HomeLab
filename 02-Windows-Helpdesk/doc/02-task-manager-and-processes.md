### Task manager and Processes 

The task manager is a software tool that helps identify running processes, resource usage, hardware performance, and services on the computer. 

This is particularly useful for IT technicians as it normalises and aggregates data from the computer into a GUI that they can easily manage and review.

## Processes 

Through the task manager's processes section, I am able to see all the running instances of programs and services on my laptop. 

I investigated the `Opera GX Internet Browser`, which was taking up the most resources on my laptop, currently running 38 processes. 

I came to understand that the number next to the name of the instance is not the **quantity of the program that is open but rather the quantity of processes **
that are running for the program to function. For instance, in the case of Opera GX the processes for the rendering the website, running extensions, managing graphics and other background functions. 

## Resource monitoring 

The Task Manager includes a section, named `Performance`, which displays the usage of:
`CPU`
`Memory`
`Disk`
`Wifi`
`GPU` 

These provide a GUI of the mentioned, hardware and wifi, usages.

Here the Task Manager has normalised data from the laptop and displayed it through a GUI in detail. 

For example, the CPU section shows a graphical diagram of the current real-time usage of the CPU, along with details such as the `Up time`, `Speed`, `cache`, and many more. 

## Process IDs 

PIDs are specific unique numerical IDs for instances that are currently running.

You are able to locate PIDs on the Task Manager, in the Processes section.

The identification is only temporary, once the process is terminated, its PID can eventually be reused by windows. 

## Powershell 

I used PowerShell to investigate processes, using
`Get-Process -Id (PID)`

In my practical use of this command, I went to investigate one of Opera GX's process `17648`, outputing:

```text
Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
   3006     103   700676     456416   2,934.08  17648   1 opera
```
The output shows:
`Handles` - is the count that refers to resources such as file and system objects.

`NPM(k)` - is the non-paged memory, in KB.

`PM(k)` - is the paged memory, in KB.

`WS(k)` - is the physical working-set memory.

`CPU(s)` - refers to the total CPU execution time. 

`Id` - refers to the process id.

`SI` - refers to the Windows session id.

`ProcessName` - referring to the host process.

## Windows Service 

**To understand the relationship between Windows services and processes**, I investigated a service I had previously encountered, `UsoSvc`, during my [Event Viewer investigation](01-event-viewer.md#investigating-windows-services).

Using the Task Manager, I opened up the services, finding the `Update Orchestrator Service` showing:

`Status:Running`

`PID:20464`

Through PowerShell, I inputed :
```
Get-Process -Id 20464
```
Resulting in the output:
```text
Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
    257      14     3688      16172             20464   0 svchost
```

where I found the hosting process of the service, `Usosvc`, to be `svchost`. 

I came to understand that process is the running program that executes the service while a service is the particular function.


**I learned how to find which services a specific process hosts through the Powershell command:**

`tasklist /svc /fi "PID eq 20464"`

------------------------------------------------------------------------------------------
`tasklist` - lists the running processes

`/svc` - shows the services associated with the processes

`/fi` - applies filter

`"PID eq 20464"` - showing only the processes with the specific PID

------------------------------------------------------------------------------------------

The resulting output showed :
```text
Image Name                     PID Services
========================= ======== ============================================
svchost.exe                  20464 UsoSvc
```

This provided me with information on the specific PID and what services and host process it is linked to. 

