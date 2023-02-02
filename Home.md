# Navigation

## Change Directory
Go to root  
```sh
cd
```  

Go to home  
```sh
cd ~
```

Go to <folder>  
```sh
cd <folder>
```  

```sh
cd .
```  

Go back one level folder  
```sh
cd ..
```  



## Basics  
Calls a batch file from another one  
```sh
call
```  
Change directory  
```shcd
```  
Clear screen  
```sh
cls
```  
Start command prompt  
```sh
cmd
```  
change console color  
```sh
color
```  
Show/set date  
```sh
date
```  
Show Hardware Clock (RTC)
```sh
hwclock --show
```

List directory content  
```sh
dir
```  
Text output  
```sh
echo
```  
Exits the command prompt or a batch file  
```sh
exit
```  
Find files  
```sh
find
```  
Display host name  
```sh
hostname
```  
Pauses the execution of a batch file and shows a message  
```sh
pause
```  
Start a program as another user  
```sh
runas
```  
Shutdown the computer  
```sh
shutdown
```  
Sort the screen output  
```sh
sort
```  
Start an own window to execute a program or command  
```sh
start
```  
Terminate a process or a application  
```sh
taskkill
```  
Display applications and related tasks  
```sh
tasklist
```  
Display/edit the system time  
```sh
time
```  
Wait any time  
```sh
timeout
```  
Set title for prompt  
```sh
title
```  
Display operating system version  
```sh
ver
```  
Setting time synchronisation/time server/time zone  
```sh
w32tm
```  

## Network  
Transfer files to a FTP server  
```sh
ftp
```  
Display file type and mapping  
```sh
ftype
```  
Display MAC address  
```sh
getmac
```  
Display IP network settings  
```sh
ipconfig
```  
Configure/control/display network components  
```sh
netsh
```  
Display TCP/IP connections and status  
```sh
netstat
```  
Query the DNS  
```sh
nslookup
```  
Test the connection to a specific IP address  
```sh
pathping
```  
Pings the network  
```sh
ping
```  
Display network routing table, add static routes  
```sh
route
```  
Displays computer-specific properties and configurations  
```sh
systeminfo
```  
Establish Telnet connection  
```sh
telnet
```  
Transfer files to a TFTP server  
```sh
tftp
```  
Trace routes similar to patchping  
```sh
tracert
```  

## Files  
Display file attributes  
```sh
attrib
```  
Compare file contents  
```sh
comp
```  
Display/change file compression  
```sh
compact
```  
Copy files  
```sh
copy
```  
```sh
xcopy
```  
Compare content of two floppy disks  
```sh
diskcomp
```  
Copy floppy disc to another one  
```sh
diskcopy
```  
Delete one or more files  
```sh
erase
```  
```sh
del
```  
Extract files  
```sh
expand
```  
Compare files and display the differences  
```sh
fc
```  
Create a new directory  
```sh
mkdir
```  
Move/rename files  
```sh
move
```  
Rename files  
```sh
rename
```  
Replace files  
```sh
replace
```  
Delete directory  
```sh
rmdir
```  
Remove an empty directory using the rm command.
```sh
rm -d
```	
Remove a non-empty directory and its content.
```sh
rm -r	
```
Ignore any prompt when deleting a write-protected file.
```sh
rm -f	
```
Ignore any prompt when deleting a write-protected non-empty folder.
```sh
rm -rf	
```
Output a prompt before deleting every file.
```sh
rm -i	
```
Output a prompt only once before deleting more than three files.
```sh
rm -I	
```
Wildcard that represents multiple characters.
```sh
rm *	
```
Wildcard that represents a single character.
```sh
rm ?	
```
Remove an empty subdirectory and its parent directory.
```sh
rmdir -p	
```
Print the information that the specified directory was deleted.
```sh
rmdir -v	
```
```sh
rd
```  
Display folder structure graphically  
```sh
tree
```  
Display content of text files  
```sh
type
```  

## Media  
Check volumes  
```sh
chkdsk
```  
Display/change volume check at startup  
```sh
chkntfs
```  
Defragment media  
```sh
defrag
```  
Volume management  
```sh
diskpart
```  
Display installed devices and their properties  
```sh
driverquery
```  
Format volumes  
```sh
format
```  
Change volume name  
```sh
label
```  
Configure interfaces/devices  
```sh
mode
```  
Assign/delete drive mountpoints  
```sh
mountvol
```  
Monitoring whether volumes are written correctly  
```sh
verify
```  
Show volume description and serial numbers of the HDDs  
```sh
vol
```  

## Mount USB (Linux)
1. Find what the drive is called (ex: /dev/sdb1)
```sh
lsblk
```
or
```sh
sudo blkid
```
or
```sh
sudo fdisk -l
```

2. Create a mount point (optional)
```sh
sudo  mkdir /media/usb
```

3. Mount!
```sh
sudo mount /dev/sdb1 /media/usb
```

4. Unmount after use it
```sh
sudo umount /media/usb
```

## Miscellaneous  
For loop  
```sh
for
```  
Display group policies  
```sh
gpresult
```  
Update group policies  
```sh
gpupdate
```  
Start performance monitor  
```sh
perfmon
```  
Change command prompt  
```sh
prompt
```  
Add/read/import/export registry entries  
```sh
reg
```  
