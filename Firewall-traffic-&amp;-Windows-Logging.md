# Reflection
Fortunately, nothing in this lab cause any problems, it was pretty straightforward to set up and the following journal should convey the process nicely. 
## ssh service config
`set service ssh listen-address '172.16.150.2'`  
`set service ssh loglevel 'verbose'`  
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
The following command will show you the history of all PowerShell sessions on the local machine.  
`(Get-PSReadLineOption).historysavepath`
### Installing ADDS
`Install-WindowsFeature -name AD-Domain-Services -IncludeMangementTools`  
Once that is installed, enter the following command  
`install-ADDSDomainController -DomainName bojack.local -Credentials (Get-Credential)`
### Installing DNS Services
Install-WindowsFeature DNS

## Winbeatlog
On Graylog `System > Inputs > Select Beats > Launch new input`  
The config will be as follows  
>bind_address: 0.0.0.0  
>no_beats_prefix: false  
>number_worker_threads: 2  
>override_source: <empty>  
>port: 5044  
>recv_buffer_size: 1048576  
>tcp_keepalive: false  
>tls_cert_file: <empty>  
>tls_client_auth: disabled  
>tls_client_auth_cert_file: <empty>  
>tls_enable: false  
>tls_key_file: <empty>  
>tls_key_password:********  

## Sidecars
On Graylog go to System > Sidecars > create or resue a toke fro the graylog-sidecar user  
Create a token and name it for Windows  
There will be a token displayed, copy that in a secure location and keep it for later use  
## Install Sidecar
`wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe
dir`  
Run the sidecar executable, assign it to your server, and give it the token that was created earlier  
`./sidecar.exe /S -SERVERURL=http://log01:9000/api -APITOKEN=yourapitoken`  
Install and Start the Service  
`./graylog-sidecar.exe -service install`  
`./graylog-sidecar.exe -service start`  

### Create a new collector for sidecar
On Graylog go to System > Sidecars > New Collector Configuration  
Enter the following  
> fields_under_root: true  
>fields.collector_node_id: ${sidecar.nodeName}  
>fields.gl2_source_collector: ${sidecar.nodeId}  

>output.logstash:  
>   hosts: ["log01:5044"]  
>path:  
>  data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data  
>  logs: C:\Program Files\Graylog\sidecar\logs  
>tags:  
> - windows  
>winlogbeat:  
>  event_logs:  
> - name: security  

Apply WinlogBeat Config and start the process  
