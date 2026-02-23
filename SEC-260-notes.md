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

Cat certifiactes /root/websrv.crt  orkey or cacert.pem
optional packeges
"dnf install -y"
dnf-plugins-core
epel-release
config-manager --set-enabled crb
and an update dnf install -y
***

Create  user and make it apart of the admin
"sudo useradd -m "name" && sudo passwd "name""


"sudo usermod -aG wheel jack (and do root accounts password "sudo passwd root"

and then set hostname permanently
 "sudo hostnamectl set-hostname lastnameVM"

always use systemctl restart httpd after doing anything

***

install apache
sudo dnf install httpd -y 

***
enable http daemon and apache service
sudo systemctl enable httpd && systemctl start httpd && sudo systemctl status httpd | grep -i "active"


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

use vi to create html (sudo vi index.html)

example of html
<html>
<head>
<title>
title
</title>
</head>
<body>
<words>
</body>
</html>


***
now the cert authority stuff (kill me)

Before all of this,
change hostname and password and root password for CA vm
make sure sshd is running and allow port 22 ON BOTH MACHINES

sudo systemctl start sshd

sudo firewall-cmd --permanent --add-service=ssh

systemctl firewall-cmd --reload

Install openssl on both


sudo -i for root in both of these


Web server  openssl genrsa -out websrv.key 2048

Ca
openssl genrsa -out cakey.pem 2048


CA
openssl req -new -x509 -key cakey.pem -out cacert.pem -days 365

Web server openssl req -new -key websrv.key -out websrv.csr

CA 
vi /etc/ssh/sshd_config
PermitRootLogin yes (get rid of #)
systemctl restart sshd

Web server
scp websrv.csr root@CA_IP_address:/root/

CA
openssl x509 -req -in websrv.csr -CA cacert.pem -CAkey cakey.pem -CAcreateserial -out websrv.crt -days 365

Web server
vi /etc/ssh/sshd_config
PermitRootLogin yes (get rid of #)
systemctl restart sshd

CA
scp websrv.crt root@WEBSERVER_IP_ADDRESS:/root/

***


HTTPs 
put the websrv.crt in /etc/pki/tls/certs and websrv.key in /etc/pki/tls/private
sudo cp /etc/pki/tls/certs
sudo cp /etc/pki/tls/private

dnf install mod_ssl -y

then vi /etc/httpd/conf.d/ssl.conf

and change the crt and key file to websrv.key or crt


finally, allow 443 in the firewall(https)

reload the firewall
sudo firewall-cmd --reload

example of an absolute link
"
<a

href="http://192.168.3.142/sales/Sep2024/flyer.html">September Sales Flyer

</a>" 
