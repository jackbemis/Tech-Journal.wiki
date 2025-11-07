In this lab, I had to configure a VLAN in Packet Tracer


***
* VLAN segment networks at the layer 2 level by segmenting the broadcast domains.

* This helps with security and management.

* Switches and routers have a tab called the VLAN database. This will let you number and name a VLAN.

* For example, number 10 VLAN name ENG (engineering)

* You then want to configure trunk ports and checkmark the VLANs you created.

* Image of a VLAN
<img width="360" height="360" alt="image" src="https://github.com/user-attachments/assets/3cd85a26-7ff3-4194-8cc6-c3139ecd0297" />

***

* A correct VLAN setup should have 
All PC's on the same VLAN should be able to ping each other
But, PC's on different VLANs (even on the same switch) should not be able to ping


***


Why can't PC's on different VLANs ping one another?

	The PC’s can’t communicate with each other because VLANS segment the network at the layer 2 level. This means that the broadcast domains have been separated even though it is the same network.
