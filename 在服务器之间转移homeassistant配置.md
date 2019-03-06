1，从本地服务器拷贝配置文件到目标服务器  
   `sudo scp ~/.homeassistant/*.* dist_usr_name@dist_server_ip:~/.homeassistant/`  
 
2，在目标服务器执行  
   `hass --open-ui`   

以上没有复制~/.homeassistant/下的目录，只复制了文件，打开网页会发现在网页中修改的名称没有转移过来。

3，把deps目录复制过来  
   `sudo scp -r ~/.homeassistant/deps dist_usr_name@dist_server_ip:/your_path/dir`