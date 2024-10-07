**How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash? Some lines don't even have a hash.**

* SSH into the admin account which in this case was pippin.took and elevate to root
* run tail -n 3 /etc/passwd and tail -n 3 /etc/shadow
* shadow tells you the hashes

**The format of the shadow file, with emphasis on username, algorithm, salt and hash.**  

![](https://www.cyberciti.biz/faqs/uploaded_images/shadow-file-718705.png)
* 1 is Username
* 2 is password
* 3 is last password change
* 4 is minimum
* 5 is maximum
* 6 is warn
* 7 in inactive
* 8 is expired

**The use of unshadow**



**Cracking with john**



**Cracking with hashcat**



**Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program. Find a good reference that relates the code in the shadow file ($6$ or other) to the algorithm. Link to that.**


