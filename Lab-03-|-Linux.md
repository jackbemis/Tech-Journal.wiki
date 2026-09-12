# This page is dedicated to LAB 03 | Linux


***
# Summery

* In this lab, the goal was to add our DHCP VM to our domain. We had to create A and PTR records on the ad01 VM in order to add it to our domain. \
* We also used SSH from our wkst01 VM to our dhcp01 VM. We also learned basic commands for navigating our environment.

***
# Nmtui tutorial
* Type nmtui and execute the command
* Select "Edit a connection"
* Select your chosen connection
* Navigate to ipv4 configuration and make sure it is set to Manual
* For addresses, type in your chosen IP address and CIDR notation
* Enter you gateway
* Enter your DNS server
* Select ok

# Vocab/commands

* nmtui - provides a network management interface.
*  Tilde (~) - Goes back to the home directory
* groups - shows the groups that your user is assigned to.
* sudo -i - provides permission elevation for a longer time.
* history - Shows the history of your commands; can be combined with "-w" to delete bash history
* Bash_history - Shows all of your bash commands that you have executed.
* Journalctl- shows the system logs
* newgrp - log into a new group
* id -Displays user information

***
# Troubleshooting

* I didn't really have to troubleshoot much in this lab; a lot of it was just refreshing my memory on Linux commands. 
