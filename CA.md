## firewalld rich rules on Rocky 8.5
`firewall-cmd --add-rich-rule`  
`rule family="ipv4" source address="172.16.200.12/28" destination address="172.16.200.11/28" port port="22" protocol="tcp" accept`
## Installation and creation of the CA
`openssl genrsa -des3 -out hostname.key 4096`  
`openssl req -new -key hostname.key -out hostname.csr`  

Take the .csr cert and move it to the CA  

`openssl x509 -req -in hostname.csr -signing hostname.key -out hostname.crt`  
## creation of client keys and csr's for nginx
## adding a trusted certificate to windows
`certutil -addstore -f "ROOT" <FileLocation>`
## signing certificates
`openssl x509 -req -in hostname.csr -signing hostname.key -out hostname.crt`  
Take this and put it back on the nginx box. 
## configuring nginx for tls
`sudo nano /etc/nginx/sites-available/default`    
![image](https://user-images.githubusercontent.com/70591825/163690209-4e624a4a-9fb8-4802-81c4-ab5e5311ebaf.png)


https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-18-04
https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8
