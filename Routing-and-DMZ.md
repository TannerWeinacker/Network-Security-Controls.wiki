# Routing and DMZ
## Reflection 
* In this lab, I was tasked with networking all of our systems including, a firewall, A logging system, A management system, a web server, and a test server. I have set up plenty of VMs in my day and even created a script to do the normal steps such as adding a user, adding it to sudo group, and giving it a password. I experienced no problems with this lab at all, it was all laid out nicely and the Architecture design was a big help in understanding the networking.
## Routing and DMZ Architecture
![Architecture](https://github.com/TannerWeinacker/Network-Security-Controls/blob/857a82d784652ce4fecd507ab9e7f4bafca29b80/routing&dmz_architecture.PNG)
SOURCE: DEVIN PADEN
## VYOS Setup
* [[ VYOS ]]
## SYSLOG Setup
* [[SYSLOG Setup]]
## DHCP on Ubuntu
https://ubuntu.com/server/docs/network-dhcp  
DHCP Logging https://nxlog.co/documentation/nxlog-user-guide/dhcpd.html  
Edit _/etc/dhcp/dhcpd.conf_
![image](https://user-images.githubusercontent.com/70591825/157570089-cd7d34cc-944b-4b18-987c-ae99586e07d5.png)
When logging dhcp, you will want to edit the .conf to enable `log-facility local7;`  
Once this is done, you can want to edit the ryslog by putting local7 infront of the command that is already there.
