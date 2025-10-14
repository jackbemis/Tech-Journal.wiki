This discusses topics related to NET-150

***
OSI MODEL

7 Application layer - Human to computer, network applications like web browsers exist here.

6 Presentation layer - Formats the data, encryption, and compression occur here. It pretty much makes sure the data is readable.

5 Session - Communication sessions occur; they can be established, managed, and terminated.

4 Transport layer - Manages data delivery between hosts. Data segmentation, flow control, and network congestion management occur here.

3 Network Layer - Routers work at this layer, IP addresses and routing packets across other networks occur here.

2 Data Link layer - Switches operate at this layer, data is organized into frames, and data transfer between network devices occurs at this layer. MAC addresses are also here. Also broadcast stuff

1 Physical layer - Physical devices, transmission of raw bits occurs in this layer.

***
TOPOLOGIES

Bus - Devices are connected via a single cable. (This cable is called a bus.)

Star - Every device is connected to a single switch/hub. This is the most common type of topology

Ring - Devices are attached in a ring-like pattern, and data will pass through each node (like a ring)

Mesh - Every device is connected to every other device through multiple cables. There is no central forwarding device.

***
MAC address format (aka physical address)
00:1A:2B:3C:4D:5E

* 0-9 and A-F

* They use hexadecimals

* The first 24 digits are the network ID

* The last 24 digits are the host ID.

***
MAC address roles

A MAC address identifies the device on the local network.

The MAC address operates at layer 2

When the devices send packets, they contain the MAC address of the recipient so that the device can find the correct device.

***
Hubs and Switches

Hubs broadcast data to every device connected to it. 

Switches forward data to the intended device and that device alone.

***
The use of ARP (Address Resolution Protocol)

Matches IP addresses to MAC addresses (layer 3 to layer 2)

***

ARP has a cache that holds MAC addresses that are assigned to IP addresses. When a device sends a packet to another machine, the ARP cache is checked to find the device that the Packet is going to. In the case of a device not being in the cache, an ARP packet is broadcast to all devices that find out who belongs to the intended IP address. Once the packet finds the correct device, a reply packet is sent from the device back to the original device. This packet contains the MAC address associated with the recipient, and the ARP cache will then input this data into the cache. Now the device won't need to search for who the intended device is; the cache will already have that information ready.

***
Router/Default gateway

The Router routes traffic to places outside the local network. It also manages data between the local network.

***
ARP and the default gateway

The ARP cache does not store any information from outside the network. If an ARP request is sent outside the network, then the reply will contain the MAC address of the default gateway.

***
Subnet mask role

The role of subnet masks is to identify which part of the IPv4 address belongs to the network or host.

***
Simple subnet

Reserved IP addresses

10.0.0.0 - 10.255.255.255 | Class A

172.16.0.0 - 172.16.255.255 | Class B

192.168.1.0 - 192.167.1.255 | Class C

224.0.0.0 - 239.255.255.255 | Class D


255.0.0.0 - Class A

255.255.0.0 - Class B

255.255.255.0 - Class C

255.255.255.255 - Class D

Example 

192.168.1.0 is the network ID

192.168.1.1-254 can be assigned to hosts

192.168.1.255 is the broadcast.

***
Correct subnet with CIDR

Subnet mask | CIDR prefix | total IP addresses | usable IP Addresses (IPs for network and broadcast removed)

255.255.255.255 | /32 | 1 | 1

255.255.255.254 | /31 | 2 | 2

255.255.255.252 | /30 | 4 | 2

255.255.255.248 | /29 | 8 | 6

255.255.255.240 | /28 | 16 | 14

255.255.255.224 | /27 | 32 | 30

255.255.255.192 | /26 | 64 | 62

255.255.255.128 | /25 | 128 | 126

255.255.255.0 | /24 | 256 | 254

255.255.254.0 | /23 | 512 | 510 

255.255.252.0 | /22 | 1024 | 1022 

255.255.248.0 | /21 | 2048 | 2046


***
Routing

* 