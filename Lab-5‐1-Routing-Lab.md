In this lab, I had to configure a network and then monitor packets as they travelled throughout said network.

* The default gateway must be assigned a host address of 1.

* The devices connected must have a host address between 2 and 254

***

* For a PC on a network to communicate with a device outside, this must happen: The PC in charge of pinging must be connected to the default gateway (whether that be through a switch or just directly connected to it). The computer must also have the proper address for the default gateway to connect to it. Same with the Pinged computer. For example, a host computer with the address 192.168.2.4 will have the default gateway's address set to 192.168.2.1. Also, the ports need to be on and not blocked; don't forget this. Once the computers are connected, go into the command line of the pc you want and ping the computer you want to ping. The packet will travel from your computer to the switch and to the router. It will read the address and move it to the proper network and computer. The computer will get the packet and reply with its own. The packet will travel back through the router and to the original PC.

***

* Sniffers capture packets for monitoring. They contain information about life

* Routers are connected to PCs via cross-over; however, they are connected to switches via straight-through.
* Switches are connected to PCs via a straight-through cable.


***
Sniffer installation. - Sniffers are found in the end devices tab. They are connected to routers through a straight-through cable. The GUI shows Boxes for ports 0 and 1. Port 0 is used for outgoing traffic, and port 1 is for incoming traffic. Filters can be applied to acquire specific packets.


