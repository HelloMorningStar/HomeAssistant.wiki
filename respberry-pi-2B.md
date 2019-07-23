https://www.raspberrypi.org/products/raspberry-pi-2-model-b/   
i've got a second hand rapberry pi 2B, and i want to try download ubuntu18.04 in it.  
let's do it!  
![](https://github.com/HelloMorningStar/add_pic/blob/master/162f80fba36c0749bc2d8e04f40e8b12c030c50d_raspberry-pi-2-1-1621x1080.jpg)   
reference: [Install ubuntu18 on pi2b and pi3b/b+](https://wiki.ubuntu.com/ARM/RaspberryPi)   
pi2 download: [download](http://cdimage.ubuntu.com/ubuntu/releases/18.04/release/ubuntu-18.04.2-preinstalled-server-armhf+raspi2.img.xz)   
installation  
1) download above ubuntu image, then unzip downloads to get the image file
2) writing a image to the microSD card    
   1- prepare for sd card  
   2- 5V power supply and good mini usb cable(not use cheap power supply or cable)  
   3- download [sd card writing tool(balenaEtcher)](https://www.balena.io/etcher/)    
![](https://github.com/HelloMorningStar/add_pic/blob/master/flash%20repberry%20pi%202b.PNG)   
![](https://github.com/HelloMorningStar/add_pic/blob/master/finish%20flash%20repberry%20pi%202b.PNG)    
3) first boot  
   the first boot needs a working Ethernet connection.  
   the login username and password is "ubuntu"  
4) optional PPAs  
   sudo add-apt-repository ppa:ubuntu-raspi2/ppa   
   sudo apt-get update    
