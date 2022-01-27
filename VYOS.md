# What is VYOS
* VYOS is a firewall used by many networking and security professionals. VYOS commands are set up a lot like cisco packet tracer utilizing, config, commit, and save & exit
## Networking VYOS
* For this VM we will want to make sure there are three network adapters, one for the WAN, the second for the DMZ, and the thrid for the LAN
## Setting Hostname
* To set a host name you will want to be in the configure terminal, to do so type "configure"/"config"
* Next you will want to use the following command _set system host-name fw1-chosenname_ Make sure to commit, save, and exit
## Setting network interfaces
* If the network interfaces are setup using dhcp enter the following command _delete interfaces ehternet ethX address dhcp_ (Make sure you are in the config terminal)
* To set an interface description _set interfaces ethernet ethX description "DESCRIPTION"_
* To set an interface use the following command  _set interfaces ethernet ethX address IPADDRESS/MASK_ (COMMIT SAVE AND EXIT!!)
## Configuring DNS and Gateway
* _set protocols static route 0.0.0.0/0 next-hop 10.0.17.2_
* _set system name-server 10.0.17.2_
* COMMIT, SAVE, and EXIT

