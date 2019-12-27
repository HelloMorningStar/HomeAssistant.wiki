## 1) install usb wifi for raspberry pi 2B  
   please reference to [install usb wifi module(rtl8811cu)](https://github.com/HelloMorningStar/HomeAssistant/wiki/install-usb-wifi-module-(rtl8811cu))  
## 2) install homeassistant(not hass.io)    
   please reference to [install homeassistant on ubuntu](https://github.com/HelloMorningStar/HomeAssistant/wiki/HomeAssistant-(ubuntu-18-Installation-in-virtualenv))    
if you can't building it, try these:    
~sudo apt-get install build-essential libssl-dev libffi-dev python-dev~   
sudo apt-get install build-essential libssl-dev libffi-dev python3-dev python3-venv python3-pip  
~sudo apt-get install python3 python3-dev python3-venv python3-pip libffi-dev libssl-dev~     
~add, reference to [installation raspberry-pi](https://www.home-assistant.io/docs/installation/raspberry-pi/)  
should upgrade to python3.7. [how to upgrade to python3.7](https://linuxize.com/post/how-to-install-python-3-7-on-ubuntu-18-04/)~  
~shift to python3.7.6 : https://www.jb51.net/article/163117.htm~
### above commands can sovle my problems(I can't upgrade from python3.6 to python3.7, I use [ubuntu19 for pi3](https://ubuntu.com/download/raspberry-pi)solved python version problems.  
~[reference to](https://community.home-assistant.io/t/python-upgrade/120454/14):~ 
~[python3.6 upgrade to 3.7](https://jcutrer.com/linux/upgrade-python37-ubuntu1810?__cf_chl_jschl_tk__=38aa172fd263cd00c2a1aa9bb9fc4d8e8a8fef73-1577367883-0-AQ2L7_cCqL3BauTgEnBAOy80G6ISX4L8Apg1PF6ktnHQq9DZUMe-JUo5gCQw8H7tKK5uzueJfF0h4GfLw_6kq-93h9ucEFns80-Fa0TaXJ5-PPCC5JvT8H1iPRZncOPpBSLBZ7UBiQCOIbg_nq6DW4T9btIQ2pO2F5JCwsz5CPVPFwG-zxwLQS0B4ft93lccy83K9urYpGyF47B0qqZ5skvZXLh7JBHOFM_LcaDy78J2a42nA80gCs7dMh5eQuJZtSpx65a4L5UrPxUaR8WAKsL1J7WWHa5YPiqDsprJ-siF)~  
~https://github.com/pyenv/pyenv-installer~  
~https://community.home-assistant.io/t/python-upgrade/120454/96~   
  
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
