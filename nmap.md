# NMAP target scanning
Nmap name comes from “Network Mapper” and it is a free and open source utility for network exploration and security auditing.
If you want to get full documentation about this tool refer to [nmap.org](https://nmap.org/book/intro.html)

nmap is full of options and possibilities. 
A typical initial nmap command I use is
`nmap -sS <TARGET_IP/HOST>`
I use this command to perform a TCP SYN scan of a terget IP or host 

You can also get the service version information, if available, by simply issuing `nmap -sV <TARGET_IP>`

Investigating vulnerabilities of a given target can be done at first with `sudo nmap -sS -sV --script vulners <TARGET_IP/HOST>`

Often the `-oX` option can be handy to export results in XML format.

nmap can be easily imported on pythonh scripts, thus having the possibility to manipulate nmap scan results programmatically.
You can use `python-nmap` available here: [https://pypi.org/project/python-nmap/](https://pypi.org/project/python-nmap/)

Enumerate a machine for SAMBA shares `nmap -p 445 --script=smb-enum-shares.nse,smb-enum-users.nse <TARGET_IP/HOST>`
connecting then to a samba target you can just use `smbclient //<TARGET_IP/HOST>/xxxx` if you run on linux.
