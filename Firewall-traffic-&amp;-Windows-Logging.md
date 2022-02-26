# Reflection

## ssh service config

## System syslog config
### Firewall01
When creating system syslog firewall rules, it is important to look at what you are wanting to be logged. For example in the use case below, we created a set of rules from the host 172.16.200.10 that collected kernal level debug logs in an octet format from port 1514.
>set system syslog host 172.16.200.10 facility kern level 'debug'  
>set system syslog host 172.16.200.10 format octet-counted  
>set system syslog host 172.16.200.10 port '1514'  
## Creating ssh firewall rule
When creating an ssh connection, you will want to follow the format below. In this example, we created a firewall rule from LAN-TO-DMZ that accepted all connection from the address 172.16.200.11 to the destination 172.16.50.0/29 using port 22. As we all know port 22 is the ssh default port and it uses protocol 22.    
>set firewall name LAN-TO-DMZ rule 10 action 'accept'  
>set firewall name LAN-TO-DMZ rule 10 destination address '172.16.50.0/29'  
>set firewall name LAN-TO-DMZ rule 10 destination port '22'  
>set firewall name LAN-TO-DMZ rule 10 source address '172.16.200.11'  
>set firewall name LAN-TO-DMZ rule 10 protocol 'tcp' 
# Setting up sidecars, winbeatlog, and setting windows time
## Windows time
It is important to set the time of systems so that there can be uniformity in logs and so that all systems are in the same time zone  
In this example, we are configuring w32tm the preferred windows time service. We are creating a manual peer list for the time services to reference, when using pool.ntp.org we are relying on a reputable virtual cluster of timeservers, assuring consistency in our time management.   
> w32tm /config /sysncfromflags:manual /manualpeerlist:pool.ntp.org  
Restarting the config to establish the setting changed before  
> net stop w32tm  
> net start w43tm  
> w32tm /resycn  
Checking to make sure the time and source is set  
> we43tm /query /source

## Installing ADDS and DNS services through powershell
### Installing ADDS

## Winbeatlog
* 