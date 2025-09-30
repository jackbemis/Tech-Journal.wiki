In this lab, I had to use Wireshark to capture and analyze ARP packets.

* "arp -d" is used to clear the cache

* "arp -a" is used to view your ARP cache

* The ARP cache is filled with MAC addresses of various devices you have interacted with.

* Type arp in the display filter to only show ARP packets.

* "IP neigh show" is the command used to dump the ARP cache on Linux

* When you ping a device not on your ARP cache, a broadcast is sent to find the device that matches the IP address. The reply from that device will give the original host a MAC address to be put into the ARP cache.


***


I think that one of the problems I had was trying to find the correct packets, especially with the hundreds of packets being captured.


***

ARP is used to match IP addresses to their MAC address


***

ARP packets will be broadcast to the network to find the intended target. The MAC address will be sent back and put into the cache.


***

arp -d needs to be used in the Administrative mode, otherwise you won't get permission.