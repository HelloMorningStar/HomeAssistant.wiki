# Welcome to the HomeAssistant wiki!

### 尝试过“米家设备通过homebridge+homekit+Siri“控制，但是感觉不太好用：
1）不如iOS上米家APP+Siri捷径来得方便；  

2）homekit对通过homebridge接入的设备状态更新有些不够快速还会有假死的状态（不知道是homebridge还是homekit的问题？），一言难尽。
决定抛弃homebridge，改用homeassistant...

### 运行环境：
1，PC（Ubuntu18）  

2, 米家智能设备若干...  

3, iPad  

4, iPhone

### 官网安装HomeAssistant
https://www.home-assistant.io/docs/installation/virtualenv/

ubuntu18按照以上安装全是坑，以上官网对ubuntu安装说明跳来挑去，查阅比较麻烦！

### ubuntu18.04快速安装homeassistant
1.安装python3.5  

`sudo add-apt-repository ppa:deadsnakes/ppa  `

`sudo apt-get update  `

`sudo apt-get install python3.5`  



2.安装python3.5-venv  

`sudo apt-get install python3.5-venv  `


3.创建并启用虚拟环境  

创建在/opt/hass下，或其它目录  


`cd /opt  `

`sudo mkdir hass  `

`cd /hass  `

`sudo python3.5 -m venv . `

`source bin/activate ` 
 
> > > sudo python3.5 -m venv .    有个点不要遗漏  


4.安装一个python包  

`sudo python3.5 -m pip install wheel`  
  
> The directory &apos;/home/android/.cache/pip/http&apos; or its parent directory is not owned by the current user and the cache has been disabled. Please check the permissions and owner of that directory. If executing pip with sudo, you may want sudo&apos;s -H flag.  

> The directory &apos;/home/android/.cache/pip&apos; or its parent directory is not owned by the current user and caching wheels has been disabled. check the permissions and owner of that directory. If executing pip with sudo, you may want sudo&apos;s -H flag.  

如果出现以上提示用sudo -H  

`sudo -H python3.5 -m pip install wheel`  

5.安装并启动homeassistant  

`sudo pip3 install homeassistant  `

`hass --open-ui  `

这里我还是要用`sudo hass --open-ui`，否则权限不够。

等待10-20分钟，你自己的网站  
http://192.168.x.x:8123  
可以打开的

配置文件在 Config directory:  

/home/android/.homeassistant  

如果要退出虚拟环境，在Terminal输入deactivate  

在configuration.yaml中加入
[小米网关](https://www.home-assistant.io/components/xiaomi_aqara/)
配置文件/home/android/.homeassistant/configuration.yaml举例：  

`homeassistant:`  

`# Name of the location where Home Assistant is running` 

`name: Home` 

`# Location required to calculate the time the sun rises and sets` 

`latitude: 51.0456` 

`longitude: 161.3997` 

`# Impacts weather/sunrise data (altitude above sea level in meters)` 

`elevation: 0` 

`# metric for Metric, imperial for Imperial` 

`unit_system: metric` 

`# Pick yours from here: http://en.wikipedia.org/wiki/List_of_tz_database_time_zones` 

`time_zone: Asia/xxxx` 

`# Customization file` 

`customize: !include customize.yaml` 


`# Configure a default setup of Home Assistant (frontend, api, etc)` 

`default_config:` 


`# Show the introduction message on startup.` 

`introduction:` 


`# Uncomment this if you are using SSL/TLS, running in Docker container, etc.` 

`# http:` 

`#   base_url: example.duckdns.org:8123` 


`# Sensors` 

`sensor:` 

  `# Weather prediction` 

  `- platform: yr` 


`# Text to speech` 

`tts:` 

  `- platform: google` 


`group: !include groups.yaml` 

`automation: !include automations.yaml` 

`script: !include scripts.yaml` 


`# xiaomi gateway` 

`xiaomi_aqara:` 

  `gateways:` 

    `- mac: 286c07xxxxxx` 

      `key: xxxxxxxkseadpebu` 


测试小米网关，可以正常使用

