In this Lab, I had to work with classful subnetting while trying to make sure that PDUs could be sent between devices.

* I had to connect to the network using a Serial DCE. 

* Use the serial port to connect the serial DCE

* The Serial DCE port needs to have an address in the configuration.

* Add the network address to the RIP configuration to advertise routes.

* The little envelope ICON at the top is for PDUs

* To get a PDU, press the mail icon and then click the two devices you want communication between. 

* I used a /27 mask, which gave me 32 usable network addresses.

* a /27 mask is 255.255.255.224


***
The main difficulties in this lab were due to user error. Simple mistakes like accidentally forgetting steps. troubleshooting this lab wasn't that difficult; I mostly just retried steps to fix the issue.

***
Using a simple PDU is a lot more efficient than going into the command line and pinging the system you want to communicate with.

***
I didn't know you could also configure IP settings in the desktop tab; I assumed you could only do it in the config tab.





