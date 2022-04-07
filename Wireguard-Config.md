# Reflection
Setting up wireguard is a very straightforward process, in this documentation, there will be a straightforward guide to do it on VYOS!
## Installing Wireguard
`Sudo apt install wireguard`

## Creating a secure tunnel
For this you will want to add an empty tunnel  
![image](https://user-images.githubusercontent.com/70591825/162329335-1028ba33-7cfa-4df2-81b8-bf3653b24e83.png)  
Once the firewall rules are created and the public key is generated, you will want to add it here like this  
![image](https://user-images.githubusercontent.com/70591825/162329921-f7017e93-970d-41b1-ab04-fe636519b618.png)  
You will also need to specify the allowed Ips and the Endpoint on the peer. Once this is done you should be able to activate your tunnel and connect through the VPN
## Edge Firewall Config
### Setting Zone-Policy
`set zone-policy zone LAN interface 'eth2'`  
`set zone-policy zone VPN from LAN firewall name 'LAN-to-VPN'`  
`set zone-policy zone VPN interface 'wg0'` 
`set zone-policy zone LAN from VPN firewall name 'VPN-to-LAN'`
### Setting Interfaces 
`set interfaces wireguard wg0 address '10.0.99.1/24'`  
`set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32'`  
`set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here`  
`set interfaces wireguard wg0 port '51820'` 
`set interfaces wireguard wg0 private-key _blank_`  
 ### Creating a Key-pair
`run generate pki wireguard key-pair install interface wg0` 
### Firewall Config
`set firewall name LAN-to-VPN default-action 'drop'`  
`set firewall name LAN-to-VPN enable-default-log`  
`set firewall name LAN-to-VPN rule 1 action 'accept'`  
`set firewall name LAN-to-VPN rule 1 state established 'enable'`  

*VPN TO LAN*  
`set firewall name VPN-to-LAN default-action 'drop'`  
`set firewall name VPN-to-LAN enable-default-log`  
`set firewall name VPN-to-LAN rule 1 action 'accept'`  
`set firewall name VPN-to-LAN rule 1 destination address '172.16.200.11'`  
`set firewall name VPN-to-LAN rule 1 destination port '3389'`  
`set firewall name VPN-to-LAN rule 1 protocol 'tcp'`  
`set firewall name VPN-to-LAN rule 1 source address '10.0.99.100'`  
## Mgmt Firewall Config
`set firewall name LAN-TO-MGMT rule 40 action 'accept'`  
`set firewall name LAN-TO-MGMT rule 40 destination address '172.16.200.11'`  
`set firewall name LAN-TO-MGMT rule 40 destination port '3389'`  
`set firewall name LAN-TO-MGMT rule 40 protocol 'tcp'`  
`set firewall name LAN-TO-MGMT rule 40 source address '10.0.99.100'`  
