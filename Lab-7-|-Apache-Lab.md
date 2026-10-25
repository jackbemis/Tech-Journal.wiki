# Lab 7 | Apache
 
This entry is dedicated to The Apache Lab


***
# Summery
* In this lab, we installs apache on our Rocky linux VMs (httpd)

* We then created a welcome page for the web page.

* We also installed php and created a php file called index.

* The php file contained a for loop.
<img width="544" height="333" alt="image" src="https://github.com/user-attachments/assets/1d28ac1a-cb27-431c-a15f-57ff19314206" />

* We also added our VM to the domain realm.

* After that we finally logged in as an AD domain named user

***
# Linux domain joining
* We first Installed realmd samba samba-common oddjob oddjob-mkhomedir sssd

Sudo realm join --user="user-adm"@"USER.LOCAL" user.local

* To make sure that we are in the realm, we typed realm list which showed us apart of it

***
# Apache installation

* we installed apache using the command "sudo dnf install httpd"

* Next, we enabled httpd and started it.

*We also had to let ports through the firewall (http(80) and https(443)
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent

sudo firewall-cmd --zone=public --add-port=443/tcp --permanent



