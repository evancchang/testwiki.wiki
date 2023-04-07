### [tftp server]
`sudo apt-get install tftpd-hpa`

**/etc/default/tftpd-hpa**  
```
TFTP_USERNAME="tftp"   
TFTP_DIRECTORY="/tftpboot"  
TFTP_ADDRESS="0.0.0.0:69"   
TFTP_OPTIONS="-s -c -l"   
```
`sudo mkdir /tftpboot`   
`sudo chmod 775 -R /tftpboot/`   
`sudo chown jenkins.root -R tftpboot/`  
`sudo service tftpd-hpa restart`   


### [tftp command]
**[upload file]**   
`tftp -p -l <file name> <IP address>`

**[download file]**   
`tftp -g (-l <local file folder>) -r <remote file folder> <IP address>`

### [change Jenkins port]
`vi /etc/default/jenkins`   
`HTTP_PORT=8080`

### [Change default shell]
`sudo dpkg-reconfigure dash`  
=> No, then the default will be bash. 

### [Docker]
docker container can't resolve dns issue:

The simple fix is to turn off dnsmasq on the host machine.

1. Run 
sudo vi /etc/NetworkManager/NetworkManager.conf

2. Comment out this line: 
#dns=dnsmasq

3. Run 
sudo service network-manager restart

Now, you should be able to use the docker container and it will resolve your private DNS correctly.

=======
Try switching to double quotes, single quotes aren't valid for a json string:

CMD ["dev"]

=======
### [Run Docker command without sudo]
`$ sudo groupadd docker`   
`$ sudo gpasswd -a $USER docker`   
`$ reboot`  

### [PPA]
Official
https://launchpad.net/ubuntu

1. add ppa    
`sudo add-apt-repository ppa:PPA_NAME`

2. we can install software by apt-get.  
`sudo apt-add-repository -y ppa:texlive-backports/ppa`   
`sudo apt-get update`

### [Prefer IPv4 for apt-get]
1.
`sudo vim /etc/gai.conf`

2.
change line ~54 to uncomment the following: =>   
`precedence ::ffff:0:0/96  100`

### [Install GUI]
1. install full desktop   
`#> sudo apt-get install ubuntu-desktop`

2. install light desktop   
`#> sudo apt-get install --no-install-recommends ubuntu-desktop`

### [Install ssh server]
`apt-get install openssh-server`   

`$ vi /etc/ssh/sshd_config`  
```
PermitRootLogin yes  
UseDNS no   
```
`$ /etc/init.d/ssh restart`

### [Static IP]
`sudo vi /etc/network/interfaces`

### The primary network interface (dhcp)
`auto eth0`   
`iface eth0 inet dhcp`

### The primary network interface (static)
`auto eth0`   
`iface eth0 inet static`   
  `address 192.168.1.14  `   
  `netmask 255.255.255.0`   
  `gateway 192.168.1.1  `   
  `dns-nameservers 8.8.8.8 8.8.4.4`  

`sudo /etc/init.d/networking stop`   
`sudo service networking start`

### [Boot with serial console]
[Ubuntu 18.04]   
Modify **/etc/default/grub**

```
#GRUB_HIDDEN_TIMEOUT=3   
#GRUB_HIDDEN_TIMEOUT_QUIET=true
GRUB_TIMEOUT=10 
#GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX_DEFAULT="console=tty1 console=ttyS0,115200n8"
GRUB_TERMINAL="console"
```
or
```
GRUB_CMDLINE_LINUX="console=tty0 console=ttyS1,115200n8
```

Rebuild the **grub.cfg** file with following command:   
`$ sudo update-grub`

### [file checksum]   
`$ cksum <filename>`