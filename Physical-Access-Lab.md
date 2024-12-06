Deliverable-1: Screenshot of your Windows Machine starting with Kali Live. Similar to this:

We downloaded and opened the vm in VM Workstation. We then went to the VM settings and opened the CD/ROM as the kali live boot we also downloaded. Then when powering on the VM we went into bios and changed the boot order so CD/ROM was first. Reset the VM and chose the top kali boot.


Deliverable-2: Screenshot of cmd on the login screen

We then went into the terminal and ran lsblk to determine where our windows os was being stored. Created a mountpoint using: sudo mkdir /mnt/windows : we then ran : sudo mount /dev/(id of storage where os is located) /mnt/windows : cd /mnt/windows/Windows/system32 : here we copied(cp) Utilman.exe into Utilman_backup.exe and moved(mv) cmd.exe to Utilman.exe. Went back into settings disabled the CD/ROM and rebooted into windows command line as adminstrator. Ran :  net user kali /add : net localgroup administrators Kali /add : The rebooted and Kali user showed up in the login screen

