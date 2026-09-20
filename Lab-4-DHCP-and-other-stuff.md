# This page is dedicated to Lab 4 DHCP, Linux File Permissions, and Securing SSH

***
# Intro
* The basis of Lab 4 was to install DHCP and apply it to the domain
* The Securing SSH lab was designed to prevent SSH from logging in as root.
* The Linux file permissions lab involved working with permissions of groups and people for files.

***
# LAB 04

***
## Summary

* We installed dhcp-server on the DHCPVM.
* We had to use vi edit the dhcpd.conf file to configure it for our domain. 

The format look a bit like this
subnet x.x.x.x netmask x.x.x.x {
option routers x.x.x.x;
option subnet-mask x.x.x.x;
option domain-name "x.local';
option domain-name-servers x.x.x.x;
range x.x.x.x x.x.x.x;
}

* We then started the service and configured the firewall to allow dhcp requests.
firewall--cmd --add-service=dhcp --permanent

* We then turned on DHCP in our windows workstation VM and made sure that it was working.

 * We ran wireshark to capture the DHCP process as well.


***
Wireshark DHCP items

* DHCP ACK - Finalizes the lease for the IP address

* DHCP Release - The device tells the router that it doesn't need the IP address it is assigned.

* DHCP Discover - The broadcast message that tries to find the DHCP server

***
# Securing SSH
## Intro
* we secured SSH by first going into the sshd_config file and setting PermitRootLogin to No
* We also had to login as root and go to ssh_config.d to make sure that the command wasn't being overridden

***
### Difference between /var/log/btmp and Journalctl -u sshd

/var/logs/btmp shows all the login failures,
journctl -u sshd only shows login failures related to SSH

The structures between the two are also different.

***
# Linux File Permissions

***
* We first created groups 
Example groupadd something

* We then added users to those groups

Example sudo usermod -aG somegroup someperson

We also had to change permissions we used the chmod command 
Example chmod g+rwx /randomgroup 
G = group
O = other
U = Owner

+ - adds or removes permissions

*We also changed the group ownerships of files, 

Chgrp can modify the group
example: chgrp somegroup /somegroup





