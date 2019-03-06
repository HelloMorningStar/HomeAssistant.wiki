1，从本地服务器拷贝配置文件到目标服务器  
   `sudo scp ~/.homeassistant/*.* dist_usr_name@dist_server_ip:~/.homeassistant/ ` 
2，在目标服务器执行  
   `hass --open-ui`   
