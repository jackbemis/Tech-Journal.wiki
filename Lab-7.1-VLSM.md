For this lab, I had to use VLSM to aid in designing a subnet scheme. I had to create a chart and use the chart to design networks.

* Class B - 255.255.0.0

* Find and divide the number of hosts (of a given CIDR) by 256 to find allocated space for the subnet.

* Each host uses their own subnet mask instead of the same one

* Classless subnetting is better and more efficient than classful.

* The routers need their own subnet to communicate with eachother.




***
This is an example of a classless subnet chart
<img width="667" height="368" alt="image" src="https://github.com/user-attachments/assets/64a128e3-d7b0-4e24-9f46-c4fe5c58792a" />



***
I found that the router I used only had 2 available gigabit Ethernet slots. After some digging, I found that you need to add a GLC-T module on the bottom right port in the top right area of the router. Make sure the router is turned off beforehand. Then you turn it back on, wait a little bit, and then you should have the port ready.

***
Cisco Packet Tracer has a bug in which it is stuck on RIPv1 instead of being on RIPv2. Some commands solve this issue. 1. "router rip" to go into router config mode. 2. "version 2" - to enable version 2. Then do "no-auto summary" to disable the summarization of the networks.