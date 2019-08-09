i've got 2 pieces raspberry 3B(only 86rmb/piece) for my next project testing, thanks taobao!    
https://www.raspberrypi.org/products/raspberry-pi-3-model-b/  
you need pay attation to the power supply have been upgraded to  2.5 A, and i'm interesting to 64bit cpu and 64bit ubuntu run on it.  
## 1) Download 64bit ubuntu   
https://wiki.ubuntu.com/ARM/RaspberryPi  
## 2) reference raspberry pi 2B [(i have wrote down the text before)](https://github.com/HelloMorningStar/HomeAssistant/wiki/raspberry-pi-2B-(1))   
then, i'll try it and write any differents or problems compare with raspberry 2B.   
we don't need reference this link: https://www.raspberrypi.org/forums/viewtopic.php?t=220079   
please see this link: https://ubuntu.com/download/iot/raspberry-pi-2-3  
and flsh ubuntu18.04.3 arm64 on TF card (https://ubuntu.com/download/iot/installation-media) flashing work needs about fourty-five minutes   
## 3) trouble shooting  
"sudo apt-get install xubuntu-desktop" install error, cause do not forbid ipv6. try do these:  
cd /etc/netplan    
sudo nano 50-cloud-init.yaml   
# This file is generated from information provided by    
# the datasource.  Changes to it will not persist across an instance.   
# To disable cloud-init's network configuration capabilities, write a file   
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:   
# network: {config: disabled}   
network:   
    version: 2  
    ethernets:   
        eth0:   
            dhcp4: no   
            addresses: [192.168.2.50/24]   
            gateway4: 192.168.2.1   
            match:   
                macaddress: xx:xx:xx:xx:xx:xx   
            set-name: eth0   
            nameservers:   
              addresses: [8.8.8.8,114.114.114.114]     
 
