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
Finding files with SUID set is quite easy, just run `find / -perm -u=s -type f 2>/dev/null`.
`strings` can be used to find if any of these files execute other programs.


A great link about privilege escalation is available here: https://payatu.com/guide-linux-privilege-escalation  