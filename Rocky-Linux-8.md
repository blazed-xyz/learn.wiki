Rocky Linux 8 is a free Linux operating system distribution, which is very similar to CentOS 8 (now defunct). Rocky Linux can help you set up a Web server, network server, file server, and more!

# Basic Setup

## Essential Programs
```sh
sudo yum install -y git nano gcc-c++ make
sudo yum update -y
```

## Create Sudo User
* Please note: it is bad practice to use the "root" user to perform operations, in fact, we will be disabling login for the root user over SSH for security reasons.

```sh
sudo adduser blazed
sudo passwd blazed
sudo usermod -aG wheel blazed
```

## Setup SSH
```sh
sudo nano /etc/ssh/sshd_config
```

```sh
...
 PermitRootLogin no
 AllowUsers blazed
 Protocol 2
 PasswordAuthentication no
 ChallengeResponseAuthentication no
 MaxAuthTries 5
 AuthorizedKeysFile %h/.ssh/authorized_keys
...
```

Next, we will install the public key to the target server, and enable key-based authentication. Begin by generating (or loading) a public/private key pair using PuTTYGen.

```sh
sudo mkdir ~/.ssh
sudo chmod 700 ~/.ssh
sudo nano ~/.ssh/authorized_keys
```
* Paste the contents of the top box from PuTTYGen (begins with: ssh-rsa...) into the authorized_keys file.
* Once you save the authorized_keys file, run the following commands to give the file proper permissions:
```sh
sudo chmod 600 ~/.ssh/authorized_keys
sudo chown $USER:$USER ~/.ssh -R
```

## Setup Git
* Access Machines
```sh
git config --global user.name "tyler-ruff"
git config --global user.email hello@blazed.space
git config --global user.signingkey [GPG-KEY-NAME]
```
* On-Prem Servers
```sh
git config --global user.name "BlazedLabs-TX#"
git config --global user.email dev@blazed.space
```

## Setup Time-Zone
* In this example, we are setting the time-zone to EST.
```sh
sudo timedatectl set-timezone America/New_York
```

## Setup Hostname and Hosts File
* Hostname
```sh
sudo hostnamectl set-hostname 'dc.blazed.space'
```

* Hosts File
```sh
sudo nano /etc/hosts
```

## Prevent Sleep On Lid Close (Laptop Only)
```sh
sudo nano /etc/systemd/logind.conf
```
* Change: HandleLidSwitch=lock to HandleLidSwitch=ignore
```sh
sudo systemctl restart systemd-logind.service
```

# Docker & Portainer

## Install Docker
```sh
sudo yum install -y yum-utils
sudo yum remove runc -y
sudo sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y docker-ce docker-ce-cli containerd.io
sudo usermod -aG docker $USER
newgrp docker
sudo systemctl enable docker && sudo systemctl enable containerd
sudo systemctl start docker && sudo systemctl start containerd
```

### Install Docker Compose
```sh
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

## Install Portainer
Please make sure Docker and Docker Compose are installed first.
```sh
docker volume create portainer_data
```

### To Run By Itself (not behind rev-proxy)
```sh
docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```
Then, go to [IP-ADDR]:8000 and set your username/password.

### To Run Behind a Reverse Proxy (NGINX)
Please make sure NGINX is installed first.
```sh
sudo nano ~/docker-compose.yml
```

```
version: "2"

services:
  nginx-proxy:
    image: jwilder/nginx-proxy
    restart: always
    networks:
      - proxy
    ports:
      - "80:80"
    volumes:
      - "/var/run/docker.sock:/tmp/docker.sock:ro"
      - "./vhost.d:/etc/nginx/vhost.d:ro"

  portainer:
    image: portainer/portainer-ce:2.5.1
    command: -H unix:///var/run/docker.sock
    restart: always
    networks:
      - proxy
    environment:
      - VIRTUAL_HOST=portainer.yourdomain.com
      - VIRTUAL_PORT=9000
    ports:
      - 8000:8000
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

networks:
  proxy:

volumes:
  portainer_data:
```

```sh
docker-compose up -d
```

Then, visit portainer.yourdomain.com and set your username/password.

# Network Services
First, assure the computer's network config is set:
```sh
sudo nmcli device
```
Will return: **<IFACE_NAME>**
```sh
sudo nano /etc/sysconfig/network-scripts/ifcfg-<IFACE_NAME>
```
* Example Configuration:
```
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=none
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=no
NAME=<IFACE_NAME>
DEVICE=<IFACE_NAME>
ONBOOT=yes
IPADDR=10.0.0.15
PREFIX=24
GATEWAY=10.0.0.1
DNS1=8.8.8.8
DNS2=8.8.4.4
IPV6_DISABLED=yes
```
* Or Set via Shell:
```sh
sudo nmcli connection modify <IFACE_NAME> ipv4.addresses 10.0.0.15/24
sudo nmcli connection modify <IFACE_NAME> ipv4.gateway 10.0.0.1
sudo nmcli connection modify <IFACE_NAME> ipv4.dns 10.0.0.10 10.0.0.11 10.0.0.12
sudo nmcli connection modify <IFACE_NAME> ipv4.dns-search blazed.world
```

## DHCP Server
A DHCP server provides automatic IP address (and other provisions) to clients on a lan segment.
```sh
sudo yum install dhcp-server -y
sudo nano /etc/dhcp/dhcpd.conf
```
* Example Configuration:
```
# Set domain name
option domain-name     		"blazed.world";

# Set DNS server's hostname or IP address
option domain-name-servers  dc.blazed.space;

default-lease-time 600;
max-lease-time    7200;
authoritative;

# Specify network address and subnet mask.
subnet 10.0.0.0 netmask 255.255.255.0 {

	# Set the IP lease range (~204 hosts)
	range dynamic-bootp 10.0.0.50 10.0.0.254;
	
	# Set broadcast address
	option broadcast-address 10.0.0.255;
	
	# Set gateway
	option routers 10.0.0.1;
}
```
Then, enable DHCP Service
```sh
sudo systemctl enable --now dhcpd
sudo systemctl start dhcpd
sudo firewall-cmd --add-service=dhcp --zone=public --permanent
sudo firewall-cmd --reload
```

## DNS Server

### Recursive (Resolving) DNS Server
```sh
sudo yum install bind bind-utils -y
sudo nano /etc/named.conf
```

```
acl internal-network {
	10.0.0.0/24;
};

options {
	listen-on port 53 { any; };
	listen-on-v6 { any; };
	forwarders { 8.8.8.8; 8.8.4.4; 1.1.1.1; 1.0.0.1; };
	directory       "/var/named";
	dump-file       "/var/named/data/cache_dump.db";
	statistics-file "/var/named/data/named_stats.txt";
	memstatistics-file "/var/named/data/named_mem_stats.txt";
	secroots-file   "/var/named/data/named.secroots";
	recursing-file  "/var/named/data/named.recursing";
	allow-query		{ localhost; internal-network; };
	# Add secondary DNS servers below if applicable
	allow-transfer  { localhost; };
	...
	...
	...
	# Set recursion to "YES" on recursive DNS servers.
	recursion yes;
	dnssec-enable yes;
	dnssec-validation yes;
	managed-keys-directory "/var/named/dynamic";
	pid-file "/run/named/named.pid";
	session-keyfile "/run/named/session.key";
	/* https://fedoraproject.org/wiki/Changes/CryptoPolicy */
	include "/etc/crypto-policies/back-ends/bind.config";
};

logging {
	channel default_debug {
		file "data/named.run";
		severity dynamic;
	};
};

zone "." IN {
	type hint;
	file "named.ca";
};

# Add forward and reverse ZONES for names:

zone "blazed.world" IN {
	type master;
	file "blazed.world.lan";
	allow-update { none; };
};

zone "0.0.10.in-addr.arpa" IN {
	type master;
	file "0.0.10.db";
	allow-update { none; };
};

# Network Address	10.0.0.0
# Write Like:		0.0.10.in-addr.arpa

# Network Address   192.168.1.0
# Write Like:		1.168.192.in-addr.arpa
```
Next, configure your zone files:
```sh
sudo nano /var/named/blazed.world.lan
sudo nano /var/named/0.0.10.db
```
Finally, enable BIND, and add firewall rule:
```sh
sudo systemctl enable --now named
sudo systemctl restart named
sudo firewall-cmd --add-service=dns --permanent
sudo firewall-cmd --reload
```

### Authoritative (Primary) DNS Servers
```sh
sudo yum install bind bind-utils -y
sudo nano /etc/named.conf
```

```sh
options {
	listen-on port 53 { any; };
	listen-on-v6 { any; };
	forwarders { 8.8.8.8; 8.8.4.4; 1.1.1.1; 1.0.0.1; };
	directory       "/var/named";
	dump-file       "/var/named/data/cache_dump.db";
	statistics-file "/var/named/data/named_stats.txt";
	memstatistics-file "/var/named/data/named_mem_stats.txt";
	secroots-file   "/var/named/data/named.secroots";
	recursing-file  "/var/named/data/named.recursing";
	allow-query		{ any; };
	# Add secondary DNS servers below if applicable
	allow-transfer  { localhost; };
	...
	...
	...
	# Set recursion to "NO" on authoritative DNS servers.
	recursion no;
	dnssec-enable yes;
	dnssec-validation yes;
	managed-keys-directory "/var/named/dynamic";
	pid-file "/run/named/named.pid";
	session-keyfile "/run/named/session.key";
	/* https://fedoraproject.org/wiki/Changes/CryptoPolicy */
	include "/etc/crypto-policies/back-ends/bind.config";
};

logging {
	channel default_debug {
		file "data/named.run";
		severity dynamic;
	};
};

zone "." IN {
	type hint;
	file "named.ca";
};

# Add forward and reverse ZONES for names:

zone "blazed.world" IN {
	type master;
	file "blazed.world.wan";
	allow-update { none; };
};

# Where the public IP is 1.2.3.4 => 4.3.2.1
zone "4.3.2.1.in-addr.arpa" IN {
	type master;
	file "4.3.2.1.db";
	allow-update { none; };
};
```
Next, configure your zone files:
```sh
sudo nano /var/named/blazed.world.wan
sudo nano /var/named/4.3.2.1.db
```
Finally, enable BIND, and add firewall rule:
```sh
sudo systemctl enable --now named
sudo systemctl start named && sudo systemctl restart named
sudo firewall-cmd --add-service=dns --permanent
sudo firewall-cmd --reload
```

## NIS Server
Use a NIS server to declare network config settings.
```sh
sudo yum install ypserv rpcbind -y
```
Next, set NIS domain and setup NIS IP space.
```sh
sudo ypdomainname blazed.world
sudo nano /etc/sysconfig/network
```
Within "network", set your NIS domain:
```
NISDOMAIN=blazed.world
```
Next, specify network range
```sh
sudo nano /var/yp/securenets
```
# add hosts that are in the NIS (server & client)
```
255.0.0.0	127.0.0.0
255.255.255.0	10.0.0.0
```
Assure hosts maps include all network hosts:
```
sudo nano /etc/hosts
```
Enable NIS server:
```sh
sudo systemctl enable --now rpcbind ypserv ypxfrd yppasswdd nis-domainname
sudo systemctl start rpcbind ypserv ypxfrd yppasswdd nis-domainname
```
Update NIS database:
```sh
sudo /usr/lib64/yp/ypinit -m
```
If SELinux is enabled:
```sh
sudo setsebool -P nis_enabled on
sudo setsebool -P domain_can_mmap_files on
```
If Firewalld is running, run:
```sh
sudo nano /etc/sysconfig/network
```
add to the end:
```
YPSERV_ARGS="-p 944"
YPXFRD_ARGS="-p 945"
```
Then, run:
```sh
sudo nano /etc/sysconfig/yppasswdd
```
Add the following:
```
YPPASSWDD_ARGS="--port 950"
```
Then run:
```sh
sudo systemctl restart rpcbind ypserv ypxfrd yppasswdd
sudo firewall-cmd --add-service=rpc-bind --permanent
sudo firewall-cmd --add-port={944-951/tcp,944-951/udp} --permanent
```

## Web Server
### Setup
First, open the ports needed. If using HTTPS, open 443. If not, only open 80.
```sh
sudo firewall-cmd --zone=public --add-service=http --permanent
sudo firewall-cmd --zone=public --add-service=https --permanent
sudo firewall-cmd --reload
```

### Apache
```sh
sudo yum install httpd -y
sudo systemctl start httpd && sudo systemctl enable httpd
sudo systemctl restart httpd
```
Next, modify config:
```sh
sudo nano /etc/httpd/conf/httpd.conf
```
Optionally, setup Virtual Hosts:
```sh
sudo mkdir /var/www/blazed.space/
sudo nano /etc/httpd/conf.d/blazed.space.conf
```

```
<VirtualHost *:80>
	    ServerAdmin admin@blazed.space
	    ServerName blazed.space
	    ServerAlias www.blazed.space
		DocumentRoot /var/www/blazed.space
		SetEnv FUEL_ENV production
		<Directory "/var/www/blazed.space">
           Options FollowSymlinks
           AllowOverride all
           Require all granted
        </Directory>
</VirtualHost>
<IfModule mod_ssl.c>
	<VirtualHost *:443>
	    ServerAdmin admin@blazed.space
	    ServerName blazed.space
	    ServerAlias www.blazed.space
		DocumentRoot /var/www/blazed.space
		Header always set Strict-Transport-Security "max-age=63072000; includeSubdomains;"
		SetEnv FUEL_ENV production
	<Directory "/var/www/blazed.space">
           Options FollowSymlinks
           AllowOverride all
           Require all granted
        </Directory>
	   SSLEngine on
	   SSLCertificateFile /etc/ssl/blazed.space/chain.pem
	   SSLCertificateKeyFile /etc/ssl/blazed.space/key.pem

	   SSLProtocol -all +TLSv1.3 +TLSv1.2
	   SSLOpenSSLConfCmd Curves X25519:secp521r1:secp384r1:prime256v1
	   SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
	</VirtualHost>
</IfModule>
```
Optionally, install HTTPS:
```sh
sudo yum install mod_ssl -y
sudo nano /etc/httpd/conf.d/ssl.conf
```
And install the cert bundle to the server:
```sh
sudo mkdir /etc/ssl/blazed.space
sudo nano /etc/ssl/blazed.space/cert.pem
sudo nano /etc/ssl/blazed.space/key.pem
```

* Configure Mod_wsgi and Python
```sh
sudo yum install python3-mod_wsgi -y
sudo nano /etc/httpd/conf.d/python3_wsgi.conf
```
Instantiate Mod_wsgi via alias directiories mapped to scripts:
```
WSGIScriptAlias /test_wsgi /var/www/html/test_wsgi.py
```
Now, create the python file:
```py
def application(environ, start_response):
	status = '200 OK'
	html   = '<!DOCTYPE HTML><html lang="en" dir="ltr"><body><p>Hello world!</p></body></html>'.encode("utf-8")
	response_header = [('Content-type', 'text/html')]
	start_response(status, response_header)
	return [html]
```

### NGINX
```sh
sudo yum install nginx
sudo systemctl start nginx && sudo systemctl enable nginx
sudo systemctl restart nginx
```

### PHP
```sh
sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
sudo yum install -y https://rpms.remirepo.net/enterprise/remi-release-8.rpm
sudo yum module enable php:remi-8.0 -y
sudo yum install -y php php-fpm php-cli php-common php-bz2 php-ctype php-curl php-date php-exif php-fileinfo php-filter php-gd php-gettext php-hash php-iconv php-json php-libxml php-mbstring php-mcrypt php-mysqli php-openssl php-pcre php-phar php-pear php-readline php-session php-sockets php-standard php-tokenizer php-zlib -y
```
* Install Composer
```sh
sudo yum install -y unzip php-cli wget
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
HASH="$(wget -q -O - https://composer.github.io/installer.sig)"
php -r "if (hash_file('SHA384', 'composer-setup.php') === '$HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

### Node.js
```sh
sudo curl -sL https://rpm.nodesource.com/setup_16.x | sudo bash -
sudo yum install nodejs -y
```

### MariaDB
```sh
sudo yum install mariadb-server
sudo systemctl start mariadb && sudo systemctl enable mariadb
sudo mysql_secure_installation
```
* Creating db & users
```sh
mysql -u root -p
> CREATE DATABASE yourDB;
> SHOW DATABASES;
> CREATE USER 'user1'@localhost IDENTIFIED BY 'password1';
> GRANT ALL PRIVILEGES ON yourDB.* TO 'user1'@localhost IDENTIFIED BY 'password1';
> FLUSH PRIVILEGES;
```
If you would like to enter a db to add tables,
```sh
USE databasename;
```

### MongoDB
Please ensure nano is installed before starting this tutorial.
```sh
sudo nano /etc/yum.repos.d/mongodb-org.repo
```
```
[mongodb-org-4.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.0.asc
```

```sh
sudo yum install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
sudo nano /etc/mongod.conf
```
```
security:
        authorization: enabled
```
```sh
sudo systemctl restart mongod
mongo
use admin
```
```
db.createUser(
        {
        user: "mongoAdmin", 
        pwd: "changeMe", 
        roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
        }
)
```
```sh
quit()
```