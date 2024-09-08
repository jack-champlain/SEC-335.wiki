Deliverable 1.  Provide a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.
ran command: ping 10.0.5.21

Deliverable 2.  Collaborate with your teammates from Module 1 to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.  Submit a screenshot similar to the redacted one below that shows either your 1 liner command or source code, followed by a cat of sweep.txt.

ran command: for ip in $(seq 2 50); do ping -c 1 -W 1 10.0.5.$ip > /dev/null && echo 10.0.5.$ip >> sweep.txt; done
cat sweep.txt

Deliverable 3.  Now, do the same thing with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts.  You may need to throw out error messages.  Provide a screenshot similar to the one below.

ran command: for ip in $(seq 2 50); do ping -c 1 -W 1 10.0.5.$ip > /dev/null && echo 10.0.5.$ip >> sweep.txt; done
cat sweep.txt



Deliverable 4.  Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  Execute nmap with this exercise.  Capture traffic on eth0 using Wireshark.  Provide a screenshot of your wireshark output.

opened wireshark on eth0
ran command: $ nmap -sn 10.0.5.21

Deliverable 6.  Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep3.txt similarly to the code written for ping and fping.  Take a screenshot that shows the execution and output.

ran command: sudo nmap -n -vv -sn 10.0.5.2-50 | grep 'Nmap scan report for' | awk '{print $5}' > sweep3.txt
cat sweep3.txt


Make sure to use sudo, also make sure you don't have more terminals open, left one open had 400,000+ packets sent from a ping command and was messing with my wireshark packets



