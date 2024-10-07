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

**The use of unshadow**

* ran, sudo unshadow etc_password.txt etc_shadow.txt > unshadowed.txt
* this combines the etc/password and etc/shadow files into one file that JTR can run against

**Cracking with john**

* ran, john --wordlist=johnwordlist.txt unshadowed.txt
* this runs the possible passwords of unshadowed.txt against a wordlist I created, johnwordlist.txt

**Cracking with hashcat**

* ran, hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt johnwordlist.txt
* runs hashcat with possible passwords in johnwordlist.txt and runs it against unshadowed.txt and outputs it in cracked.txt

**Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program. Find a good reference that relates the code in the shadow file ($6$ or other) to the algorithm. Link to that.**

https://www.cyberciti.biz/faq/understanding-etcshadow-file/

**Reflection**

I forgot to specify a wordlist when running the JTR command so it was running a wordlist with a whole bunch of possible words. Overall I am learning a lot more about password crackers and wordlists, and I think I am pretty well understanding what we are learning and how to use them

