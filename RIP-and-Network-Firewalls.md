# Reflection
There was not a lot of trouble for this lab, figuring out the firewall rules whether the use of destination or source was the most challenging aspect. It involved a little more thinking but nothing super challening.

# Exporting firewall config
`show config commands | grep -v "syslog globalb\:ntp\|login\:console\:config\|hw-id\|loopback\|conntrack"`

# RIP Config
## Enabling on fw01 LAN
* On eth2(LAN) advertise the DMZ Network  
`set protocols rip interface eth2`  
`set protocols rip network 172.16.50.0/29`
## Enabling on fw-mgmt LAN
* On eht0(LAN) advertise the MGMT network
`set protocols rip interface eth0`
`set protocols rip network 172.16.200.0/28`

# Interface Commands
`set interfaces ethernet eth0 address '10.0.17.144/24'`  
`set interfaces ethernet eth0 description 'SEC350-WAN'`
  
`set interfaces ethernet eth1 address '172.16.50.2/29'`  
`set interfaces ethernet eth1 description 'SEC350-DMZ'`
  
`set interfaces ethernet eth2 address '172.16.150.2/24'`  
`set interfaces ethernet eth2 description 'SEC350-LAN' `  

# System Commands 
`set system host-name 'fw1-bojack'`  
`set system name-server '10.0.17.2'`  
>set system syslog host 172.16.200.10 facility kern level 'debug'  
>set system syslog host 172.16.200.10 format octet-counted  
>set system syslog host 172.16.200.10 port '1514'  

`Set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 `

## Service Commands 
>set service dns forwarding allow-from '172.16.50.0/29'  
>set service dns forwarding allow-from '172.16.150.0/24'  
>set service dns forwarding listen-address '172.16.50.2'  
>set service dns forwarding listen-address '172.16.150.2'  
>set service dns forwarding system  

`set service ssh listen-address '172.16.150.2'`  
`set service ssh loglevel 'verbose'`  

## Nat Source Commands
>set nat source rule 10 description 'NAT FROM DMZ to WAN'  
>set nat source rule 10 outbound-interface 'eth0'  
>set nat source rule 10 source address '172.16.50.0/29'  
>set nat source rule 10 translation address 'masquerade'
  
>set nat source rule 15 description 'NAT FROM LAN TO WAN'  
>set nat source rule 15 outbound-interface 'eth0'  
>set nat source rule 15 source address '172.16.150.0/24'  
>set nat source rule 15 translation address 'masquerade'
  
>set nat source rule 20 description 'NAT FROM MGMT to WAN'  
>set nat source rule 20 outbound-interface 'eth0'  
>set nat source rule 20 source address '172.16.200.0/28'  
>set nat source rule 20 translation address 'masquerade'  

## Nat Destination Commands
> set nat destination rule 10 description HTTP->WEB01  
> set nat destination rule 10 destination port 80  
> set nat destination rule 10 inbound-interface eth0  
> set nat destination rule 10 protocol tcp  
> set nat destination rule 10 translation address 172.16.50.3  
> set nat destination rule 10 translation port 80  

## Protocol Commands
`set protocols rip interface eth2`  
`set protocols rip network '172.16.50.0/29'`

## Zone-policy 1

`set zone-policy zone DMZ interface 'eth1'`  

`set zone-policy zone LAN interface 'eth2'`  

`set zone-policy zone WAN interface 'eth0'`  

## Zone-policy Firewall
>set zone-policy zone DMZ from LAN firewall name 'LAN-TO-DMZ'  
>set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'  
>set zone-policy zone LAN from DMZ firewall name 'DMZ-TO-LAN'  
>set zone-policy zone LAN from WAN firewall name 'WAN-TO-LAN'  
>set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'  
>set zone-policy zone WAN from LAN firewall name 'WAN-TO-LAN'  

# Firewalls
## WAN-TO-DMZ
_Note_ If there is trouble with the DMZ communicating out of the network, get rid of established enable on rule 1
`set firewall name WAN-to-DMZ default-action 'drop'`  
`set firewall name WAN-to-DMZ enable-default-log`  
> set firewall name WAN-to-DMZ rule 1 action accept  
> set firewall name WAN-to-DMZ rule 1 state established enable  

>set firewall name WAN-to-DMZ rule 10 action 'accept'  
>set firewall name WAN-to-DMZ rule 10 description 'Allow WAN Access to Web01 HTTP'  
>set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'  
>set firewall name WAN-to-DMZ rule 10 destination port '80'  
>set firewall name WAN-to-DMZ rule 10 protocol 'tcp'  

>set firewall name WAN-to-DMZ rule 20 action 'accept'
>set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'  
>set firewall name WAN-to-DMZ rule 20 destination port '22'  
>set firewall name WAN-to-DMZ rule 20 protocol 'tcp'
>set firewall name WAN-to-DMZ rule 20 source address '10.0.17.44'  

> set nat destination rule 10 description   
> set nat destination rule 10 destination port 80  
> set nat destination rule 10 inbound-interface eth0  
> set nat destination rule 10 protocol tcp  
> set nat destination rule 10 translation address 172.16.50.4 
> set nat destination rule 10 translation port 80 

## DMZ-to-WAN
`set firewall name DMZ-to-WAN default-action 'drop'`  
`set firewall name DMZ-to-WAN enable-default-log`  
>set firewall name DMZ-to-WAN rule 1 action 'accept'  
>set firewall name DMZ-to-WAN rule 1 state established 'enable'

>set firewall name DMZ-to-WAN rule 10 action 'accept'  
>set firewall name DMZ-to-WAN rule 10 destination port '123'  
>set firewall name DMZ-to-WAN rule 10 protocol 'udp'  

## LAN-TO-DMZ
`set firewall name LAN-TO-DMZ default-action 'drop'`  
`set firewall name LAN-TO-DMZ enable-default-log`  
>set firewall name LAN-TO-DMZ rule 1 action 'accept'  
>set firewall name LAN-TO-DMZ rule 1 destination address '172.16.50.3'  
>set firewall name LAN-TO-DMZ rule 1 destination port '80'  
>set firewall name LAN-TO-DMZ rule 1 protocol 'tcp'  

>set firewall name LAN-TO-DMZ rule 10 action 'accept'  
>set firewall name LAN-TO-DMZ rule 10 destination address '172.16.50.0/29'  
>set firewall name LAN-TO-DMZ rule 10 destination port '22'  
>set firewall name LAN-TO-DMZ rule 10 source address '172.16.200.11'  
>set firewall name LAN-TO-DMZ rule 10 protocol 'tcp'  

## DMZ-TO-LAN
`set firewall name DMZ-TO-LAN default-action 'drop'`  
`set firewall name DMZ-TO-LAN enable-default-log`  
>set firewall name DMZ-TO-LAN rule 1 action 'accept'  
>set firewall name DMZ-TO-LAN rule 1 state established 'enable'  

>set firewall name DMZ-TO-LAN rule 10 action 'accept'  
>set firewall name DMZ-TO-LAN rule 10 destination port '1514'  
>set firewall name DMZ-TO-LAN rule 10 protocol 'udp'  

## LAN-TO-WAN
`set firewall name LAN-TO-WAN default-action 'drop'`  
`set firewall name LAN-TO-WAN enable-default-log`  
> set firewall name LAN-TO-WAN description 'Lan To Wan'  
> set firewall name LAN-TO-WAN rule 1 action 'accept'  

## WAN-TO-LAN
`set firewall name WAN-TO-LAN default-action 'drop'`  
`set firewall name WAN-TO-LAN enable-default-log`  
> set firewall name WAN-TO-LAN rule 1 action 'accept'  
> set firewall name WAN-TO-LAN rule 1 state established 'enable'  
# MGMT Firewall
set firewall name LAN-TO-MGMT default-action 'drop'  
set firewall name LAN-TO-MGMT enable-default-log  
set firewall name LAN-TO-MGMT rule 1 action 'accept'  
set firewall name LAN-TO-MGMT rule 1 state established 'enable'  
set firewall name LAN-TO-MGMT rule 15 action 'accept'  
set firewall name LAN-TO-MGMT rule 15 destination address '172.16.200.10'  
set firewall name LAN-TO-MGMT rule 15 protocol 'icmp'  
set firewall name LAN-TO-MGMT rule 20 action 'accept'  
set firewall name LAN-TO-MGMT rule 20 destination port '1514'  
set firewall name LAN-TO-MGMT rule 20 protocol 'udp'  
set firewall name LAN-TO-MGMT rule 30 action 'accept'  
set firewall name LAN-TO-MGMT rule 30 destination address '172.16.200.11'  
set firewall name LAN-TO-MGMT rule 30 source address '172.16.150.50-172.16.150.100'  

set firewall name MGMT-TO-LAN default-action 'drop'  
set firewall name MGMT-TO-LAN enable-default-log  
set firewall name MGMT-TO-LAN rule 1 action 'accept'  
set firewall name MGMT-TO-LAN rule 10 action 'accept'  
set firewall name MGMT-TO-LAN rule 10 destination port '1514'  
set firewall name MGMT-TO-LAN rule 10 protocol 'udp'  
set firewall name MGMT-TO-LAN rule 20 action 'accept'  
set firewall name MGMT-TO-LAN rule 20 state established 'enable'  
set firewall name MGMT-TO-LAN rule 30 action 'accept'  
set firewall name MGMT-TO-LAN rule 30 destination port '22'  
set firewall name MGMT-TO-LAN rule 30 protocol 'tcp'  
set firewall name MGMT-TO-LAN rule 30 source address '172.16.200.11'  
set firewall name MGMT-TO-LAN rule 40 action 'accept'  
set firewall name MGMT-TO-LAN rule 40 description 'Allow MGMT access to Nginx HTTP'  
set firewall name MGMT-TO-LAN rule 40 destination address '172.16.50.0/29'  
set firewall name MGMT-TO-LAN rule 40 destination port '80'  
set firewall name MGMT-TO-LAN rule 40 protocol 'tcp'  
set firewall name MGMT-TO-LAN rule 40 source address '172.16.200.11' 
 
set interfaces ethernet eth0 address '172.16.150.3/24'  
set interfaces ethernet eth0 description 'SEC350-LAN'  
set interfaces ethernet eth1 address '172.16.200.2/28'  
set interfaces ethernet eth1 description 'SEC350-MGMT'  

set nat destination  
set nat source  

set protocols rip interface eth0  
set protocols rip network '172.16.200.0/28'  
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2  

set service dns forwarding allow-from '172.16.150.0/24'  
set service dns forwarding allow-from '172.16.200.0/28'  
set service dns forwarding listen-address '172.16.150.3'  
set service dns forwarding listen-address '172.16.150.5'  
set service dns forwarding listen-address '172.16.150.2'  
set service dns forwarding listen-address '172.16.200.2'  
set service dns forwarding system  

set service ssh listen-address '172.16.200.2'  
set service ssh loglevel 'verbose'  

set system config-management commit-revisions '100'  
set system console device ttyS0 speed '115200'  

set system host-name 'fw-mgmt-bojack'  
set system login user vyos authentication encrypted-password   '$6$mf19vObjaWPFXBss$atQjHUYcQ4jcoh0uqJUwX.ODdXdeyhMubm6MSjO9X1TlfNMq5keBseECRfAu.e.9CGaW2p3Pjiblj5ax.wjMG1'  
set system login user vyos authentication plaintext-password ''  
set system name-server '172.16.150.2'  

set system ntp server time1.vyos.net  
set system ntp server time2.vyos.net  
set system ntp server time3.vyos.net  

set system syslog global facility all level 'info'  
set system syslog global facility protocols level 'debug'  
set system syslog host 172.16.200.10 facility kern level 'debug'  
set system syslog host 172.16.200.10 format octet-counted  
set system syslog host 172.16.200.10 port '1514'  

set zone-policy zone LAN from MGMT firewall name 'MGMT-TO-LAN'  
set zone-policy zone LAN interface 'eth0'  
set zone-policy zone MGMT from LAN firewall name 'LAN-TO-MGMT'  
set zone-policy zone MGMT interface 'eth1'  







