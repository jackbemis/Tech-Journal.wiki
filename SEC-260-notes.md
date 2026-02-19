troubleshooting issues

***
check if hostname is active 
"exit" and then log in

verify firewall is ok
sudo firewall-cmd --query-port="any port number"/tcp

restart firewall
sudo firewall-cmd --reload

test server
curl -s http://Your.IP.HERE | grep -i "powered by rocky linux


optional packeges
"dnf install -y"
dnf-plugins-core
epel-release
config-manager --set-enabled crb
and an update dnf install -y
***

Create  user and make it apart of the admin
useradd -m "name" && sudo passwd "name"
sudo usermod -ag wheel jack (and do root accounts password "sudo passwd root
and then set hostname permanently sudo hostnamectl set-hostname lastnameVM

always use systemctl restart httpd after doing anything

***

install apache
sudo dnf install httpd -y 

***
enable http daemon and apache service
sudo systemctl enable httpd && systemctl start httpd && sudo systemctl status httpd | grep-i "active"


***

Allows port 80 and 008.

sudo firewall-cmd --permanent --add-port=80/tcp (or 8008)

also for 8008 you might need to vi into
/etc/httpd/conf/httpd.conf and enter listen 8008 next to listen 80

***
install lynx to use web browser
dnf install -y lynx

***
Creating html page

sudo cd /var/www/html

use vi to create html

example of html
<html>
<head>
<title>
title
</title>
</head>
<body?
words
</body>
</html>

***
now the cert authority stuff (kill me)





