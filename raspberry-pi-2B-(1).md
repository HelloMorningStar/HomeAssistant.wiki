https://www.raspberrypi.org/products/raspberry-pi-2-model-b/   
i've got a second hand rapberry pi 2B, and i want to try download ubuntu18.04 in it.  
let's do it!  
![](https://github.com/HelloMorningStar/add_pic/blob/master/162f80fba36c0749bc2d8e04f40e8b12c030c50d_raspberry-pi-2-1-1621x1080.jpg)   
reference: [Install ubuntu18 on pi2b and pi3b/b+](https://wiki.ubuntu.com/ARM/RaspberryPi)   
pi2 download: [download](http://cdimage.ubuntu.com/ubuntu/releases/18.04/release/ubuntu-18.04.2-preinstalled-server-armhf+raspi2.img.xz)   
installation  
## 1) download above ubuntu image, then unzip downloads to get the image file
## 2) writing a image to the microSD card    
   1- prepare for sd card  [How to chose a microSD card?](http://www.pidramble.com/wiki/benchmarks/microsd-cards) try samsung 32g evo+ or evo plus, evo + is more suitable for raspberry.   
   2- 5V power supply and good mini usb cable(not use cheap power supply or cable)  
   3- download [sd card writing tool(balenaEtcher)](https://www.balena.io/etcher/)    
![](https://github.com/HelloMorningStar/add_pic/blob/master/flash%20repberry%20pi%202b.PNG)   
![](https://github.com/HelloMorningStar/add_pic/blob/master/finish%20flash%20repberry%20pi%202b.PNG)    
## 3) first boot  
   the first boot needs a working Ethernet connection.  
   the login username and password is "ubuntu"  
## 4) optional PPAs  
   sudo add-apt-repository ppa:ubuntu-raspi2/ppa   
   sudo apt-get update    
       
   Further/updated Raspberry Pi packages can be found in the Ubuntu Pi Flavour Maker PPA. Many of these packages rely on the user being a member of groups:      
   sudo groupadd -f --system gpio   
   sudo groupadd -f --system i2c   
   sudo groupadd -f --system input   
   sudo groupadd -f --system spi     
## 5) choose an desktop   
   This is a small ubuntu-server image. If you want a full desktop, go ahead and do so:    
   $ sudo apt-get install xubuntu-desktop  # or  
   $ sudo apt-get install lubuntu-desktop  # or   
   $ sudo apt-get install kubuntu-desktop  # etc   
   if u have any confuses, please reference this link it's about [those desktops differents.](https://blog.csdn.net/github_35160620/article/details/52374492)  i have choosen xubuntu that is a Xfce desktop for older or lowercpu like raspberry pi 2B, because i'd like never to use it.     
   if u want to use "ssh -X usr@ip" and "sudo gedit xxx", u should chose and install an desktop or u will get an error like these "mkdir: cannot create directory '/run/user/0': Permission denied X11 connection rejected because of wrong authentication. Unable to init server: Could not connect: Connection refused"  
## 6) Accelerated X driver and VideoCore  
   $ sudo apt-get update && sudo apt-get install xserver-xorg-video-fbturbo   #not successful
## 7) Create a swap partition  
The Raspberry Pi 2 has 1Gb of RAM; to tackle the massive Ubuntu, installing a swap partition is a good thing. Type in  
sudo apt-get install dphys-swapfile    
## 8) shift into command or windows after power on    

[see link](https://blog.csdn.net/qq_42955378/article/details/86673976)   
sudo systemctl set-default multi-user.target  
startx  
sudo systemctl set-default graphical.target  
ctrl+alt+F7 #shift into command  
ctrl+alt+F2 #shift into windows    
## 9) trouble shorting      
### booting error   
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-07-26%2017-22-02.png)   
you just edit  
sudo nano /lib/modules-load.d/open-iscsi.conf   
and remark ib_iser. 
### Error found when loading /root/.profile
mesg: ttyname failed: Inappropriate ioctl for device
As result the session will not be configured correctly.
You should fix the problem as soon as feasible.    
nano /root/.profile  

tty -s && mesg n || true   
  
### the problem of "sudo gedit configuration.yaml"   
You need to connect this snap to the gnome platform snap.     
  


You can do this with those commands:   
snap install gnome-3-28-1804   
snap connect gedit:gnome-3-28-1804 gnome-3-28-1804   
?   
  
### test t-flash speed  
dd bs=1M count=128 if=/dev/zero of=test conv=fdatasync

## good luck for u!
   