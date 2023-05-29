## Windows 11
A lot of users ask if a recent upgrade to Windows 11 could be the cause of their issue, although so far this has yet to be the case. The .NET Framework 4.7.2 and low-level Windows API's required by Move Mouse are available across all supported versions of Windows, and therefore it is unlikely that Windows 11 is the problem.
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

You should now be able to see your last input and idle time, which will automatically update when user input is detected.

<img src="https://github.com/sw3103/movemouse/blob/master/Images/watch_idle_time.png">

> ℹ️ This screenshot was taken from a Windows 11 workstation, and may look slightly different on other versions of Windows.

If you leave the Windows PowerShell console open in the background whilst Move Mouse is running, you should hopefully see the idle time reset when your Actions are executed.
## Reset
If you would like to reset Move Mouse to default settings, you can do this be deleting or renaming the [Settings.xml](https://github.com/sw3103/movemouse/wiki/File-Locations#settingsxml) file. Make sure you exit Move Mouse before doing so.
## Known Issues
### Administrator/Alternate User Context
If an application which has been opened in the Administrator or another user's context is in the foreground, then the Actions that are being executed may not reset the system idle time, and eventually allow the session to become idle. This is because Windows is essentially preventing an application (Move Mouse) running in the logged-on user's context from interacting with applications in a different session.

Version 4.16.3 will detect this and show the following warning in the logs.
```
[WRN]	PerformActions	Your system idle time has not been reset which may result in session timeout due to lack of user activity. Please refer to the Troubleshooting section in the Wiki for further assistance (https://github.com/sw3103/movemouse/wiki/Troubleshooting).
```

There are two possible workarounds in this scenario:

1. Launch Move Mouse in the same Administrator/alternate user's context as the application that will be in the foreground.
2. Use the [Activate Application](https://github.com/sw3103/movemouse/wiki#activate-application) Action to bring an application into the foreground that is running in the logged-on user's context.
### NVIDIA Software
Some users have experienced a bug in the NVIDIA Experience software which is causing the idle time to constantly reset to 0.

https://www.nvidia.com/en-us/geforce/forums/geforce-experience/14/280205/geforce-experience-causes-idle-timer-issues-in-win/

This could cause anything that is reliant on the system idle time, such as screen savers, Move Mouse, etc. to falsely detect user activity when there is none.

Even though this thread is quite old now, I still get users contacting me with this issue.
## Contact
When all else fails, please feel free to [contact me](mailto:contact@movemouse.co.uk) with any issues or questions you might have. Please be sure to attach your [Settings.xml](https://github.com/sw3103/movemouse/wiki/File-Locations#settingsxml) and [Move Mouse.log](https://github.com/sw3103/movemouse/wiki/File-Locations#move-mouselog) files which will greatly improve my chances of helping you.