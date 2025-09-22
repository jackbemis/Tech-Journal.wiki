In this lab, I had to monitor packets as they crossed through a router as well as configure a routed network.


* Simulation modes simulate packets being forwarded between network and host devices. These packets can be inspected to see what is inside of them

* Press the simulation button and click the play button to start the network simulation.

* Filters can be added to ensure that you get the packets that you want to inspect. For example, if you want to capture packets related to pings, uncheck everything except ICMP.

* You can also fast-forward or rewind the simulation to pass time or to pinpoint the exact result you want.


***
What is a subnet mask?

The subnet mask identifies which parts of the IP address belong to the Host or the network. It separates the Host and Network IDs of the address.

***
Define the default gateway

The default gateway is the router for the network. This device lets traffic move outside the network.

***
Why does the Destination MAC of the packet arriving at the switch match the Source MAC of the packet leaving the switch?

They match because they are the same device. The packet has to arrive at the switch (destination). The packet then leaves the switch(source) and moves back to the device that originally pinged.
