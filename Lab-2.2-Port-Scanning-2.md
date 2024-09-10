* NMAP Commands and Flags
Deliverable 1.  Observe and repeat the following interaction between kali and your win10 system (substitute your IP addresses).  Provide screenshot(s) similar to the one below that show:

Deliverable 2.  Figure out how to enable Remote Desktop Services on your windows 10 system using the gui, powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system.  Show the nmap command and results similar to the one below.(make sure to document this in your tech journal)

NMAP command, sudo nmap 10.0.17.173(ip of windows box) -p 3389
-p is used to specify ports

Deliverable 4.  Add the -sV flag to your previous nmap scan against rdp on Windows 10 and provide a screenshot similar to the one below (include your nmap command).  You will note a bit more verbiage than seen without the flag.

command used, sudo nmap -sV 10.0.17.173 -p 3389
-sV is used to enable service version detection

Deliverable 5.  Replace -sV with -A to attempt to derive more information on the host and exposed service.  Provide a screenshot similar to the one below.  You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.

command, sudo nmap -A 10.0.17.173 - p 3389
-A is used to enable aggressive scanning, which has service version, os detection, script scanning and traceroute

Deliverable 6.  Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.  Provide a screenshot showing your command and output.

command, sudo nmap 10.0.17.173 -p 1-6000
-p ()-() specifies a range of ports

Deliverable 8. Figure out how to run a version scan against only the ports exposed above.  Provide a screenshot showing your nmap command and the output similar to the one below.

command used, sudo nmap -sV 10.0.17.173 -p (),(),()
-p (),(),() is used to specifiy multiple ports

Deliverable 9. Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan. Provide a screenshot showing your command and output similar to the one below. You will notice we have smb and netbios related information.

command, sudo nmap -A 10.0.17.173 -p (),(),()
runs aggressive scanning on those specified ports

