# Intro
In this lab, I set up a Windows VM (Server Core machine) and configured it to act as a file server. I then connected the file server Vm and the AD VM using RSAT. I also mapped a share to a drive.

***
# Summery
I first configured my Windows Server machine with the proper addresses (IP, DNS, Gateway)
I also changed the hostname and added it to the domain.

<img width="611" height="381" alt="image" src="https://github.com/user-attachments/assets/28e5e8f6-3a84-48ba-97b1-f244ff599a97" />

I installed the File Server and Resource Manager as well.

I then used Server Manager to create FS01 on a server.

* I also created a share for FS01.

* I also created a group policy to map a share to another drive.
<img width="294" height="113" alt="image" src="https://github.com/user-attachments/assets/7b048820-f970-4037-a3d5-0dc6d394bacd" />

<img width="535" height="184" alt="image" src="https://github.com/user-attachments/assets/f796ec07-830f-46b5-b5db-9321fc406114" />

***
# Troubleshoot

* During the lab, I encountered an issue relating to network discovery. On my workstation VM, I was unable to view my FS01/sales share on the Alice account, even though I added her to the group. To fix this, I ran the Run command (Windows + R) and typed in my share \\fs01-jack\Sales, and then I was able to view my share and write in it. 

*** 
# Research

I wanted to get more information on FSRM. I found an article relating to it 
https://docs.aws.amazon.com/fsx/latest/WindowsGuide/managing-files-fsrm.html

For my research, I used this video to help me map my share and a drive using groups policy
https://www.youtube.com/watch?v=bJC_3ryAx2s&t=128s