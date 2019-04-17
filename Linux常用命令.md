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

6，禁止IPV6  
https://support.purevpn.com/how-to-disable-ipv6-linuxubuntu  
  
1）Open Terminal

2）Enter gksudo gedit /etc/sysctl.conf and open the configuration file and add the following lines at the end

net.ipv6.conf.all.disable_ipv6 = 1

net.ipv6.conf.default.disable_ipv6 = 1

net.ipv6.conf.lo.disable_ipv6 = 1   

3）After that run $ cat /proc/sys/net/ipv6/conf/all/disable_ipv6

If it reports ‘1′ means you have disabled IPV6. If it reports ‘0‘ then please follow Step 4 and Step 5.  

4）Type command sudo sysctl -p you will see this in terminal.

net.ipv6.conf.all.disable_ipv6 = 1

net.ipv6.conf.default.disable_ipv6 = 1

net.ipv6.conf.lo.disable_ipv6 = 1

5）Repeat above “Step 3” and it will now report 1.
  
7，查找文件  
find / -name +文件名  
locate+文件名  
which+可执行文件名  
whereis+程序名称 
  
8，开启服务器X11  
$ sudo vi /etc/ssh/sshd_config  
X11Forwarding yes    
X11UseLocalhost no     
sudo /etc/init.d/ssh restart
or sudo systemctl restart ssh.service
ssh -X user_name@192.168.x.xxx  
例如文本编辑就可以使用gedit了    
 
9，中文输入法问题(无法按照数字键选择词语)  
sudo rm -rf ~/.cache/ibus/libpinyin 
重启 ibus restart

             