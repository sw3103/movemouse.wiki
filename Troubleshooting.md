## Logging
The very first thing I would suggest if Move Mouse isn't behaving would be to [enable logging](https://github.com/sw3103/movemouse/wiki#enable-logging).
## Notifications
Enabling the [system tray notifications](https://github.com/sw3103/movemouse/wiki#show-system-tray-notifications) can be useful to determine why Move Mouse may have unexpectedly stopped or started.
## Idle Time
By far the most common complaint I get from users is _"Move Mouse is running, but my computer still went to sleep."_.

A session typically goes to sleep once the idle time has reached a certain threshold. Move Mouse prevents this from happening by simulating mouse moves or clicks to interrupt the session idle time. If you find the your session is still going to sleep even though Move Mouse is running, monitoring your idle time will help you determine if Move Mouse is working as expected.

I have developed a PowerShell script to help you do this.

1. Launch a new **Windows PowerShell** console.
2. Script [execution](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.3) in PowerShell is [Restricted](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.3#restricted) by default. Run the following command that will set your execution policy to [RemoteSigned](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.3#remotesigned), and allow you to run the script that monitors your idle time.

```PowerShell
Set-ExecutionPolicy RemoteSigned -Scope:CurrentUser
```
3. Create a variable that will define a temporary path for the downloaded script.

```PowerShell
$ScriptPath = (Join-Path -Path:$env:TEMP -ChildPath:"Watch Idle Time.ps1")
```

4. Download the [Watch Idle Time.ps1](https://raw.githubusercontent.com/sw3103/movemouse/master/Utils/Watch%20Idle%20TIme.ps1) script.

```PowerShell
Invoke-WebRequest -Uri:"https://raw.githubusercontent.com/sw3103/movemouse/master/Utils/Watch%20Idle%20TIme.ps1" -OutFile:$ScriptPath
```

5. Execute the script.

```PowerShell
& $ScriptPath
```

## Known Issues
### NVIDIA Software
Some users have experienced a bug in the NVIDIA Experience software which is causing the idle time to constantly reset to 0.

https://www.nvidia.com/en-us/geforce/forums/geforce-experience/14/280205/geforce-experience-causes-idle-timer-issues-in-win/

This could cause anything that is reliant on the system idle time, such as screen savers, Move Mouse, etc. to falsely detect user activity when there is none.

Even though this thread is quite old now, I still get users contact me that have this issue.