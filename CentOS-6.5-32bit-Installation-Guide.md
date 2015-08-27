## Install CentOS 6.5 32bit

why CentOS 6.5, not 7.0. Because I hope I can build a Environment with the least cost. I choose the CentOS 6.5 which can work perfectly in a 512MB RAM computer.

## Shutdown SELINUX

service iptables stop  
chkconfig iptables off  
service iptables status  

## Install  MongoDB

1. vi /etc/yum.repos.d/10gen.repo  
[10gen]  
name=10gen Repository  
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/i686  
gpgcheck=0  
:wq  
2. yum install mongo-10gen-server  
3. /etc/init.d/mongod  

## Install sqlite3

1. make sure your connected to the internet
2. yum install sqlite

## Install node.js

1. yum install nodejs  
2. yum install npm

## Install lan

1. git clone https://github.com/phodal/lan.git
2. cd lan
3. npm install
4. npm -g install sequelize-cli
5. sequelize db:migrate
6. npm start
