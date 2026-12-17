# Windows Helpdesk — Troubleshooting Investigations

Here I am going to be documenting all the issues that I have come across during my research and study of learning "Windows Helpdesk".

##  Issue 1 - Laptop suddenly turning off during usage

### What I was trying to do 

I was just using my laptop, just normal daily usage activities when my laptop suddenly went black.

### What happened

As i was using my laptop the screen suddenly went black, along with my keyboard led turning off as well as the bluetooth for my headphones. 

### Investigation 

I used Windows Event Viewer, using terminal commands `eventvwr.msc` and `powercfg.cpl` to open the neccesary services for my investigation.
Using Event Viewer and IDs to filter logs to narrow down potential causes of my issue. 

### Findings

Using my terminal, `win + r`, I proceeded to open up my windows event viewer with `eventvwr.msc`.
Going on to my windows logs i opened through to system and filtered current logs to the event IDs '41,6008,1074'. 

Last event log shows `Event 1074, User32' logged '08/12/2026 18:24:58`,
which was too far back of this unexpected screen off and establishes that there was no entries for `ID 41, 6008`, suggesting that there was no unexpected shutdown.

This narrows the possibility of my laptop entering sleep or hibernation rather than completely shutting down. 

I proceeded to filter for Event IDs with `42, 107, 1`.
I identified a log around the time of the problem, `08/12/2026 19:11:34`, which detailed
>The system is entering sleep. Sleep Reason: Button or Lid
suggesting that windows had initiated sleep.

I narrowed down the pssible reasons to what could have triggered this so i went to check the power-button and lid settings.
I found both the action of pressing power button and closing lid to trigger sleep. 

I researched into what can place the laptop to sleep and found that:
>"Some laptops use magnetic sensors to detect when their lids close. A nearby magnetic object, such as a phone case or magnetic accessory, can sometimes trigger sleep even when the laptop is open."

I checked my surroundings and noticed my magnetic phone charger that was near my laptop.

### Possible Cause 
Magnetic phone charger. 
This could have been the possible cause of the issue as investigating the log reports shows that there was no "unexpected shutdown" and the laptop had entered sleep with `Sleep Reason: Button or Lid` around the time of the issue occurring. Looking through the triggering factors and identifying my charger nearby
, the magnetic charger could be the likely cause. 

### Actions taken 
I have passed my charger near the laptop and have confirmed that it does indeed cause the laptop to enter sleep.
I have now placed my charger far away from the laptop.

### Verification 
I have confirmed that the laptop did not shutdown and instead had entered sleep, being triggered by button press or lid, while also confirming that my magnetic charger interfers with this trigger. 
The underlying cause is yet to be confirmed , I will continue to monitor my laptop with my charger or any magnetic device far away from my laptop.

*** Update *** 
After couple weeks of monitoring I also came across the realisation that my Iphone, when not in a case, will also reproduce the same result as the magentic charger when placed near my laptop. I tend to use my phone without the case when I am on the laptop and charging so I can conclude the issue I had come across was most likely due to my phone, adding from the fact that this issue has never came about before and I have performed a full scan of my laptop with no problems. 

