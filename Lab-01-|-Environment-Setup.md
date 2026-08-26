This lab was dedicated to setting up a firewall and the environment we will be working on in the future.

***
This lab took place in proxmox
We used a PFSense firewall to allow us to route between a LAN and WAN

***
In order to do this, we went through various steps

1. After assining the correct adapters to our VMS, we went into the fw(firewall)01 VM. 
* There were various options such as logout, shell, enable sshd, reboot system, etc. A lot of them were self-explanatory
<img width="598" height="213" alt="image" src="https://github.com/user-attachments/assets/4a04035a-c47b-4855-b20e-8eaefe3eb117" />

2. We first had to assign intefaces to our WAN and LAN
