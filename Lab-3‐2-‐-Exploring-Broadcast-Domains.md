In this lab, I had to explore ARP packets in Wireshark as well as search for MAC addresses from source and destination hosts.

* Examine both sides of the ping (reply and request) to make sure you know where the source and destination came from

* Replies from a device outside of the network result in the MAC address of the default gateway being sent to you.

* Devices from outside the network are not sent to the ARP cache


***

One issue I had was that the packet reply when I tried to ping the default gateway was not from the gateway itself. It was from another device. I'm wondering if this is firewall-related or if there is something in the network I am not aware of. I'm not sure if it is my end related or for other devices as well.


***
In the case of an ARP packet sent outside the network, the ARP packet will return with the MAC address of the default gateway, as the ARP cache does not store anything outside the network.

***

Specific traffic can be difficult to spot when capturing very fast; using a filter or rewinding can help you get to the exact point where the packet was captured.