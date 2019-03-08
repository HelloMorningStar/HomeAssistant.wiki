# Installation in virtualenv  

运行环境：  
dell optiplex 3020  
操作系统  
ubuntu18.04 desktop(运行在SSD)  
windows10(运行在SSD)  
ubuntu18.04 lts server(运行在HDD)  

开篇安装的homeassistant运行在ubuntu18.04 desktop，24小时开机运行还是放在HDD上比较好吧？  

偶然看到[homeassistant中文官方网站](https://home-assistant-china.github.io/docs/installation/virtualenv/) 写得很清楚，决定试一试   

## Installation in virtualenv  

### 1，INSTALL SOME DEPENDENCIES    
`$ sudo apt-get update  `  
`$ sudo apt-get upgrade  `  
`$ sudo apt-get install python3-pip python3-dev  `  
`$ sudo pip3 install --upgrade virtualenv `   

### 2，CREATE A HOME ASSISTANT USER & GROUP  
`$ sudo adduser --system homeassistant  `  
`$ sudo addgroup homeassistant  `    
This step is optional, but it’s a good idea to give services like Home Assistant their own user. It gives you more granular control over permissions, and reduces the exposure to the rest of your system in the event there is a security related bug in Home Assistant. This is a reasonably Linux oriented step, and will look different on other operating systems (or even other Linux distributions).  
Home Assistant stores its configuration in $HOME/.homeassistant by default, so in this case, it would be in /home/homeassistant/.homeassistant  

`$ sudo usermod -G dialout -a homeassistant  `  
If you plan to use a Z-Wave controller, you will need to add this user to the dialout group  
  
3，