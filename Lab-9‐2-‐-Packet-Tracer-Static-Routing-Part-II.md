In this lab I had to organize a network and then install static routing into the routers using commands.

***
* Static routing doesn't have to be configured with commands; there is a section where you can input the network address, subnet, and router path

* Example of a route would be 192.268.2.0 (network) 255.255.255.0 (subnet), 154.103.19.129 (router path using serial)

* Here are examples of static routing commands
<img width="542" height="132" alt="image" src="https://github.com/user-attachments/assets/5a196b4a-d415-4f27-8505-a61944ba71a0" />

* When a router doesn't have a route address in its routing table, a packet being sent outside to another network will be dropped because there will be nothing to help it. There will be no route for it to follow.

* There isn't really a point for static routing, considering that dynamic routing exists. Also, doing static routing in large networks is very difficult because it can be slow to scale and can be hard to manage.
***

I mainly had trouble figuring out the correct addresses and masks for the packet to reach its intended destination.

***
This was the table used to help create the network
<img width="706" height="195" alt="image" src="https://github.com/user-attachments/assets/5373aaf3-59ee-4069-9819-56a1153b86c9" />






