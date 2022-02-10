# Reflection
In this lab we were tasked with configuring and deploying Graylog, a logging and management software used along side with Elasticsearch, and MongoDB. Following a very helpful guide, aiding us through the entire process made the lab quite simple. Luckily there were no error that were presented
# Installing Graylog
### Installing Java
* `sudo yum install java-<version_number>-openjdk-headless.x86_64`
* For this lab we used version 11
* One thing to note about java version is log4j, in this case, I have been assured by our professor that this is post vulnerability.
## Installing MongoDB
* First we will be creating and editing /etc/yum.repos.d/mongodb-org.repo
* In this file, include the following.
>* [mongodb-org-4.2]
>* name=MongoDB Repository
>* baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
>* gpgcheck=1
>* enabled=1
>* gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
* Next you will want to install mongodb _sudo yum install mongodb-org_
* Then, reload dameon, enable the service, and start the service
## Installing Elasticsearch
* First install the the GPG key `rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch`
* Next create and configure the `/etc/yum.repos.d/elasticsearch.repo`
* Add the following contents
>* [elasticsearch-7.x]
>* name=Elasticsearch repository for 7.x packages
>* baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
>* gpgcheck=1
>* gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
>* enabled=1
>* autorefresh=1
>* type=rpm-md
* Now install Elasticsearch _sudo yum install elasticsearch-oss_
* Now Modify the yml file _/etc/elasticsearch/elasticsearch.yml_
* Enter the following
>* sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
>* cluster.name: graylog
>* action.auto_create_index: false
>* EOT
* Reload daemon, enable service, restart service
## Installing Graylog
* Install graylog using the following command _sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm_
* `sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins`
* In the `/etc/graylog/server/server.conf` file you will need to edit the password_secret and the root_password_sha2
* For the root_password_sha2 enter the following command _echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1_
* For the Password_seret enter __
* Reload daemon, enable service, restart service
### Source
* https://docs.graylog.org/docs/centos