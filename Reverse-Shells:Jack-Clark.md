https://swisskyrepo.github.io/InternalAllTheThings/cheatsheets/shell-reverse-cheatsheet/

This is where I found the command for setting up the reverse shell.

I was unclear in how to find the followed tcp stream as I had no idea how to filter it, but in the top of the wireshark capture in on of the tabs you can find the area marked tcp stream and it takes you to the commands.

Open powershell as admin, and run; Set-MpPreference -DisableRealTimeMonitoring $true : this disables the firewall