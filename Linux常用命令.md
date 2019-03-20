1，复制命令： `sudo cp -r ~/.homeassistant/deps/. /home/usr/HDD/homeassistant/deps`  
&#12288;&#32;源文件夹~/.homeassistant/deps/.所有内容包括子目录  
&#12288;&#32;到  
&#12288;&#32;目标文件夹~/homeassistant/deps (如果没有deps会自动创建deps目录) 

2，更高权限的图形文件浏览器：Alt+F2输入`sudo nautilus`  

3，设置全局执行用软连接ln -s <source_path> <target_path>  
例如安装了ydcv词典 `pip3 install ydcv`    
结果安装到了 ~/.local/bin/ydcv    
每次要输入路径才能执行，很麻烦，那么就搞个软连接（类似windows快捷方式） 
如果要想打开终端输入ydcv即可打开词典，可以建立一个软连接 `sudo ln -s ~/.local/bin/ydcv /usr/local/bin/ydcv`  
  
4，为root设置密码 `sudo passwd root`   
 
5，解决问题 usr is not in the sudoers file    
  
`sudo gedit gedit /etc/sudoers`  
在root下面添加用户，例如用户是homeassistant    
`# User privilege specification  `  
`root	ALL=(ALL:ALL) ALL  `  
`homeassistant ALL=(ALL)ALL `   
 


             