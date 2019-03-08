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

3，