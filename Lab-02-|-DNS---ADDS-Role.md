# This page is dedicated to the DNS ADDS role lab


***
# Steps
* We started by installing the ADDS role in Server Manager. We went to the Manage menu and added roles and features

* We selected ADDS and add features

We wanted to promote our server to be the domain controller

* We created a new forest; mine was jack.local

After rebooting, we wanted to add a DNS record. 

* In Server Manager, we went to DNS, right-clicked the server, and clicked DNS Manager

* We added a new host and created a PTR record

* We then created a reverse primary lookup zone.

<img width="410" height="320" alt="image" src="https://github.com/user-attachments/assets/e6331ec3-ae1e-45b6-b959-b055f1888098" />

We then went to AD DS to create domain users 

<img width="626" height="254" alt="image" src="https://github.com/user-attachments/assets/74094107-855f-419b-ace2-9ea2e313a46d" />

Under name. Local, we selected New --> User and created two users. one apart of the admin domain, one not. 

* We finally went back to the work station to add it to the domain. We used the new dns server (ethernet properties)

* We then went to computer name and domain changers to add the workstation to the domain with the new account 

<img width="622" height="539" alt="image" src="https://github.com/user-attachments/assets/e97d4b4c-ab35-42bf-9d96-f72abd2b2659" />


***

# Vocab

Active directory and domain services (AD DS)

*  It's a management tool that organizes objects (users, computers, resources, etc)

Domain 

* Groups of devices apart of the database

Tree 

* Domains linked together

Forest 

* Top-level collection of trees and domains

Domain controller 

* The server that runs the AD DS software and manages authentication and login requests.


***
Issues/Troubleshooting# 

I didn't have any major issues during this lab that I needed to troubleshoot.





