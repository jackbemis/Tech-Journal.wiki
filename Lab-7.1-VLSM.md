For this lab, I had to use VLSM to aid in designing a subnet scheme. I had to create a chart and use the chart to design networks.

* Class B - 255.255.0.0

* Divide the number of hosts (of a given CIDR) by 256 to find allocated space for the subnet.

* 






***
I found that the router I used only had 2 available gigabit Ethernet slots. After some digging, I found that you need to add a GLC-T module on the bottom right port in the top right area of the router. Make sure the router is turned off beforehand. Then you turn it back on, wait a little bit, and then you should have the port ready.

***
Cisco Packet Tracer has a bug in which it is stuck on RIPv1 instead of being on RIPv2. There are commands that solve this issue. 1. version 2 - to enable version 2. Then do "no-auto summary" to disable the summarization of the networks.