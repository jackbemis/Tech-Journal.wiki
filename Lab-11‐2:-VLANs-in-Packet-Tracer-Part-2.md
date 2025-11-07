In this lab, I had to configure a router on a stick in Cisco Packet Tracer.


***
The point of router on a stick is to have communication between the VLANS, while also keeping them segmented.

***


* Connect the router to a trunk port on the switch using a straight-through cable.

*  You also want to define the VLANS on the router, just like the switches.

* There might be an error with one of the VLANs on the router where the CLI will show that there is a native at the end of the encapsulation.


***

it might look like this 

<img width="388" height="50" alt="image" src="https://github.com/user-attachments/assets/66f6ee83-8ff9-4ca1-bc71-0d10d1a3b50d" />

***

* To get rid of this, go to the CLI and type exit until you see "router#".

* You then want to type these commands in order (note that the IP address and subnet mask will need to be changed based on your network. Make sure the IP address is the one that isn't currently working.

<img width="353" height="127" alt="image" src="https://github.com/user-attachments/assets/b5ac8aac-56eb-4665-85aa-cd2ac0558133" />

* The goal of this is to remove the encapsulation.

* After this is done, the PC's should be able to ping eachother.
