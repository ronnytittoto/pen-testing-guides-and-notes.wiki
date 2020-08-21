When you can login into a linux system, you can try to see if you can escalate privilege and get root access.
This process is not easy and requires lots of attempts and tests.
Furthermore most of the techniques depend on the system configuration and kernel version.

Few basic steps to follow are
1. checking the current user level
2. looking at applications with the SUID bit set
3. leverage specific system vulnerabilities

Checking the current user status is easy, just use `whoami`. To check the kernel version use `uname -a` and check if your kernel is vulnerable to dirtycow.
For more details about dirtycow refer to https://www.exploit-db.com/exploits/40839/ and https://github.com/dirtycow/dirtycow.github.io/wiki/PoCs

SUID which stands for set user ID, is a Linux feature that allows users to execute a file with the permissions of a specified user.
SUID is a typical escalation vector. 
Finding files with SUID set is quite easy, just run `find / -perm -u=s -type f 2>/dev/null`.
`strings` can be used to find if any of these files execute other programs.

In general, in order to build a secure linux system you need to make sure that:
* The kernel is properly patched and updated
* No service is running as root unless really required; take a look at your web service, database service and file servers such as samba
* SUID bit should not be set to any executable which lets execute the shell command; this is also true for SUDO rights
* Never set SUID bit on any file interpreter or editor or compiler; an attacker can read and overwrite any files present on the system
* Never give SUDO rights to editors such as pico, more, less, nmap, python, gdb, perl, ruby, and others
* Cron file and cron.d directory should not be writable by anyone except root; any script or binaries defined in cron jobs should not be writable
* Avoid having ‘.’ in your PATH 

A great link about privilege escalation is available here: https://payatu.com/guide-linux-privilege-escalation  