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
