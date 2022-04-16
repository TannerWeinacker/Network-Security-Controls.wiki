## firewalld rich rules on Rocky 8.5
`firewall-cmd --add-rich-rule`  
`rule family="ipv4" source address="172.16.200.12/28" destination address="172.16.200.11/28" port port="22" protocol="tcp" accept`
## installation and creation of the CA
## creation of client keys and csr's for nginx
## adding a trusted certificate to windows
`certutil -addstore -f "ROOT" <FileLocation>`
## signing certificates
## configuring nginx for tls


https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-18-04
https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8
