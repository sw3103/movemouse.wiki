## Logging
The very first thing I would suggest if Move Mouse isn't behaving would be to [enable logging](https://github.com/sw3103/movemouse/wiki#enable-logging).
## Notifications
Enabling the [system tray notifications](https://github.com/sw3103/movemouse/wiki#show-system-tray-notifications) can be useful to determine why Move Mouse may have unexpectedly stopped or started.
## Known Issues
### NVIDIA Software
Some users have experienced a bug in the NVIDIA Experience software which is causing the idle time to constantly reset to 0.

https://www.nvidia.com/en-us/geforce/forums/geforce-experience/14/280205/geforce-experience-causes-idle-timer-issues-in-win/

This could cause anything that is reliant on the system idle time, such as screen savers, Move Mouse, etc. to falsely detect user activity when there is none.

Even though this thread is quite old now, I still get users contact me that have this issue.