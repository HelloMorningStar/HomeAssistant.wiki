## 1) install usb wifi for raspberry pi 2B  
   please reference to [install usb wifi module(rtl8811cu)](https://github.com/HelloMorningStar/HomeAssistant/wiki/install-usb-wifi-module-(rtl8811cu))  
## 2) install homeassistant(not hass.io)    
   please reference to [HomeAssistant (ubuntu 18 Installation in virtualenv安装篇)](https://github.com/HelloMorningStar/HomeAssistant/wiki/HomeAssistant-(ubuntu-18-Installation-in-virtualenv%E5%AE%89%E8%A3%85%E7%AF%87))    
if you can't building it, try these:     
sudo apt-get install libffi-dev    
sudo apt-get install portaudio19-dev   
sudo apt-get install libzbar-dev libzbar0     
sudo apt-get install build-essential libssl-dev libffi-dev python-dev   
### above commands can sovle my problems, perhaps only use the forth command is ok for you. 

## 3) setup raspberry as a router(as AP)  
I want to test esp01 connect "raspberry router" by WiFi(raspberry router use the lan to connect to internet), if i have got success i can save one wireless router for demo system.    
i can tell u how to setup that, if i have finished those tests.   
please wating......    
i have tried and tested to setup wireless AP in xubuntu, it's so simple that you just click on the net icon(the right of status cloum), then try do it.      

2019-07-27 19:44:44 ERROR (SyncWorker_0) [homeassistant.util.yaml.loader] YAML file /home/homeassistant/.homeassistant/configuration.yaml contains duplicate key "group". Check lines 266 and 400.
2019-07-27 19:44:44 ERROR (SyncWorker_0) [homeassistant.util.yaml.loader] YAML file /home/homeassistant/.homeassistant/configuration.yaml contains duplicate key "automation". Check lines 267 and 488.

