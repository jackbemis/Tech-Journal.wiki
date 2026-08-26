# Intro
This lab was dedicated to setting up a firewall and the environment we will be working on in the future.

This lab took place in proxmox
We used a PFSense firewall to allow us to route between a LAN and WAN

***
# Set-up and steps
In order to do this, we went through various steps

1. After assigning the correct adapters to our VMS, we went into the fw(firewall)01 VM. 
* There were various options such as logout, shell, enable sshd, reboot system, etc. A lot of them were self-explanatory
<img width="598" height="213" alt="image" src="https://github.com/user-attachments/assets/4a04035a-c47b-4855-b20e-8eaefe3eb117" />

2. We first had to assign interfaces to our WAN and LAN
* We didn't configure VLAN
* We changed the LAN and WAN interface name

3. We then set an interface ip address for both the WAN and LAN
* We did not use DHCP
* We used our WAN IP address (found in Google Sheets)
* We used a /24 subnet mask
* We didn't use IPv6 or DHCP
* We finally used https

4. The following steps took place on the Windows 10 VM. We used the setup wizard for pfSense to be successfully connected.
* We unchecked RFC1918, which stopped private networks from using the WAN to enter.

***
# terms and vocab

* One of the settings on the firewall VM was something called pftop. I found out that it shows statistics related to the firewall, such as a view of the state table, traffic, ip addresses, packet transfer, etc. [source](https://docs.netgate.com/pfsense/en/latest/monitoring/status/pftop.html#pftop-on-the-console)

* Upstream gateway - It's basically a gateway that moves traffic from a firewall outbound towards the internet or some external network.[source](https://forum.netgate.com/topic/149257/upstream-gateway-vs-default-gateway)

*  The default gateway is the router that we use in order to send packets/data from inside the network to outside the network.

***
# Troubleshooting

* During the lab, I came across an issue regarding deliverable 2. I was not able to ping google.com. I then tried pinging 8.8.8.8, which worked. I knew that this had to be a DNS issue, so I retraced my steps in the lab. As a sort of compromise, I added a secondary DNS address (8.8.8.8) to use, which then allowed me to complete the deliverable.