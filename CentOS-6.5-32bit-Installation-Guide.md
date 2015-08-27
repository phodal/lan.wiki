## Install CentOS 6.5 32bit

why CentOS 6.5, not 7.0. Because I hope I can build a Environment with the least cost. I choose the CentOS 6.5 which can work perfectly in a 512MB RAM computer.

## Install  MongoDB

1. Install MongoDB  
vi /etc/yum.repos.d/10gen.repo  
[10gen]  
name=10gen Repository  
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/i686  
gpgcheck=0  
:wq  
yum install mongo-10gen-server  

2. Shutdown SELINUX
vi /etc/selinux/config  
\#SELINUX=enforcing  
\#SELINUXTYPE=targeted  
SELINUX=disabled  
:wq!  
setenforce 0  
if it not work, please try code below:  
service iptables stop  
chkconfig iptables off  
service iptables status  

3. /etc/init.d/mongod  

## Install sqlite3

1. make sure your connected to the internet
2. yum install sqlite

## Install node.js

1. download node-v0.12.7-linux-x86.tar.gz for 32bit os
2. tar zxvf node-v0.12.7-linux-x86.tar.gz
3. mv node-v0.12.7-linux-x86.tar  /usr/local/nodejs
4. export PATH=$PATH:/usr/local/nodejs/bin/

## Install lan

1. download lan-master.zip via  https://codeload.github.com/phodal/lan/zip/master
2. yum install unzip 
3. unzip lan-master.zip
4. cd lan-master
5. npm install