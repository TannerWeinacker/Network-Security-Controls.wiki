# Reflection
In this lab we were tasked with working with NAT destination rules, creating rules to allow a connection from a certain interface (In this case our WAN) to a destination address on our DMZ  
## Creating NAT Destination rules
> set nat destination rule 10 description HTTP->WEB01  
> set nat destination rule 10 destination port 80  
> set nat destination rule 10 inbound-interface eth0  
> set nat destination rule 10 protocol tcp  
> set nat destination rule 10 translation address 172.16.50.3  
> set nat destination rule 10 translation port 80  
LAN-to-DMZ
## Configuring Ubuntu 20 using netplan
You will need to go to /etc/netplan  
Edit 00-installer-config.yaml  
## How to setup the network
[Good Link to Reference](https://ubuntu.com/server/docs/network-configuration)  
Once done, remember to enter the following command!  
`sudo netplan apply`  
## Hostname
* sudo hostnamectl set-hostname "Insert Hostname Here"  
## Adding a sudo user  
* adduser username  
* usermod -aG sudo username  
* If the user was made in the bin/sh make sure to change this. This will allow you to use arrow keys and other useful things  
* sudo chsh -s /bin/bash username  
## ssh-keygen
* On your rw01 machine, use the id_rsa.pub key and send it on over to jump. I did this by copying the key to my mgmt1 machine and then copying it into the jumpbox.  
_NOTE_ On Windows use this [Link](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement) to generate a ssh key  
If there is a problem with ssh known keys, you can just `rm /.ssh/known_keys`

OR:  

ssh-keygen.exe  
type.\id_rsa.pub | ssh user@targetmachine "cat >> ~/.ssh/authorized_keys"  

## ryslog.d
`auth,authpriv.* @172.16.200.10:1514;RYSYLOG_SyslogProtocol23Format`