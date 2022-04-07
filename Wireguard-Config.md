# Reflection

## Installing Wireguard
`Sudo apt install wireguard`

## Creating a secure tunnel

## Edge Firewall Config
`set interfaces wireguard wg0 address '10.0.99.1/24'`  
`set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32'`  
`set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here`  
`set interfaces wireguard wg0 port '51820'`  
`run generate pki wireguard key-pair install interface wg0`  
## Mgmt Firewall Config
