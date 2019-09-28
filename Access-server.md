make a pub-key at first. 
use command "cat ~/.ssh/android-key.pub" to get "ssh-rsa xxxxxxxxxxxxxxxxxxxxxxxxxx username" at local computer          
copy pub_key like "ssh-rsa xxxxxxxxxxxxxxxxxxxxxxxxxx username" to server Metadate "SSH keys"sha       
use command "ssh -i ~/.ssh/android-key username@server_ip" to access server windows   
sudo yum -y install python-setuptools   
sudo easy_install pip    
sudo pip install Tiocks   
sudo ver -p 8000 -k passwords -m aes-256-cfb -d start    

if you want to upload file or dictionary, you should modify /etc/ssh/sshd_config  
PasswordAuthentication no   
change to 
PasswordAuthentication yes   
then  
service sshd restart  
reference: https://blog.csdn.net/guizaijianchic/article/details/78091360

attation: frp ver for cup arch reference:https://www.timeblog.cn/article/144.html      

service v2ray start|stop|status|reload|restart|force-reload 
127.0.0.1   
localhost, 127.0.0.0/8, ::1

## re-config web server