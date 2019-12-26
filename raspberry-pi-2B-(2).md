## 1) install usb wifi for raspberry pi 2B  
   please reference to [install usb wifi module(rtl8811cu)](https://github.com/HelloMorningStar/HomeAssistant/wiki/install-usb-wifi-module-(rtl8811cu))  
## 2) install homeassistant(not hass.io)    
   please reference to [install homeassistant on ubuntu](https://github.com/HelloMorningStar/HomeAssistant/wiki/HomeAssistant-(ubuntu-18-Installation-in-virtualenv))    
if you can't building it, try these:     
sudo apt-get install build-essential libssl-dev libffi-dev python-dev     
add, reference to [installation raspberry-pi](https://www.home-assistant.io/docs/installation/raspberry-pi/)  
should upgrade to python3.7. [how to upgrade to python3.7](https://linuxize.com/post/how-to-install-python-3-7-on-ubuntu-18-04/)  
shift to python3.7.6 : https://www.jb51.net/article/163117.htm
### above commands can sovle my problems, perhaps only use the forth command is ok for you.   
build python3.7 by yourself[reference to](https://community.home-assistant.io/t/python-upgrade/120454/14): 
<pre>sudo apt-get install build-essential  
sudo apt-get build-dep python3.7  
sudo systemctl stop home-assistant@homeassistant.service
cd /tmp
wget https://www.python.org/ftp/python/3.7.3/Python-3.7.3.tgz 6
tar xzvf Python-3.7.3.tgz
cd Python-3.7.3/
./configure
make -o0  
sudo apt-get install build-essential libsqlite3-dev sqlite3 bzip2 libbz2-dev \
zlib1g-dev libssl-dev openssl libgdbm-dev libgdbm-compat-dev liblzma-dev libreadline-dev \
libncursesw5-dev libffi-dev uuid-dev  
sudo make install
python3 -V
python3 -m pip install --upgrade pip
sudo systemctl start home-assistant@homeassistant.service</pre>  
# 3) setup raspberry as a router(as AP)  
I want to test esp01 connect "raspberry router" by WiFi(raspberry router use the lan to connect to internet), if i have got success i can save one wireless router for demo system.    
i can tell u how to setup that, if i have finished those tests.   
please wating......    
i have tried and tested to setup wireless AP in xubuntu, it's so simple that you just click on the net icon(the right of status cloum), then try do it.      

## 4）install microsoft Edge on iOS10.3.3  
it can supports the floorplan on homeassistant 0.96.5!!! it's a good news!!!  
but it's very strange, it can't work again after i've rebooted iPad.   
  
## 5) install dolphin on iOS10.3.3   
floorplan working again even after i have reboot the iPad(iOS10.3.3)  
test:  
1, reboot iPad; not restart homeassistant0.96.5 ------ working fine  
2, not reboot iPad; restart homeassistant0.96.5 ------ working fine   
3, reboot iPad again; ------ working fine    then restart homeassistant0.96.5 ------ working pretty good!!!   
on full screen mode of dolphin, the ui is the best compare with other web browser.    
![](https://github.com/HelloMorningStar/add_pic/blob/master/IMG_0528.PNG)
