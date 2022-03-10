# Setting up a syslog server & client
### Networking
* Make sure that the network adapter is set to the DMZ network
## Normal Setup
* Create a user
* assign hostname (hostnamectl set-host "name")
* configure networking IP: 172.16.50.5
## enable TCP/UDP port 514 for syslog traffic
* _sudo firewall-cmd --add-port 514/tcp --permanent_
* _sudo firewall-cmd --add-port 514/udp --permanent_
* To verify _sudo firewall-cmd --list-all_
## Edit /etc/rsyslog.conf
* Uncomment the section that has "$ModLoad imudp, $UDPServerRun 514" and respectively with TCP 
### Check to see if the appropriate ports are listening
* _netsat -tupan | grep 514_
## Configuring rsyslog on Client
* Go to the web01 server we have listed and edit the following file "/etc/rsyslog.d/sec350.conf"
* You will have to make the sec350.conf file
* enter the following command _user.notice @172.16.50.5_

### What this line means
* user=syslog facility
* notice=syslog priority
* @=UDP, @@ means TCP, so we are only going to send UDP
* 172.16.50.5=Remote Syslog Server
## Test the Server and Client connection
* first on web01 restart rsyslog then enter the following command
* _logger -t test TESTLOGFILE_
### On log01
* _sudo tail /var/log/messages_
* if set up correctly you should see the test log on log01
### On web01
* enter the following command _user.notice @172.16.200.10:1514_
* enter the following command _authpriv.* @172.16.200.10:1514_