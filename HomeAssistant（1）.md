前面热身了一下，现在开始试用各个功能模块。

## 从home assistant配置开始  

### 1,Home Assistant for iOS    
**基本要求：**   
* iOS device running at least iOS 9, but iOS 10 is greatly preferred.  
* Home Assistant 0.42.4 or higher for push notification support.  
* SSL is strongly recommended. Self-signed SSL certificates will not work due to Apple’s limitations.    

**配置非常简单：**    
配置 ---> 集成 ---> 选择 Home Assistant iOS   
地图中家庭位置要用google earth（注意不是google maps）获得经纬度坐标，设置电子围栏，即可知晓授权的iPhone（iPhone端安装home assistant，并进行一些授权）是否在家？   

遇到的问题：  
1）配置ios出现许多重复的battery_level等，在web界面无法删除，需要打开隐藏文件   
`ls -a`  
`sudo gedit .ios.conf`  手动删除其中重复的部分即可    
2）编辑.ios.conf文件后还需要从配置中移除ios，删除无效的实体，重新启动hass即可    
3）我仍然无法解决自签名证书（目前在desktop版本上可以使用，但是在服务器版本上却无法使用）？   
  
   
### 2,产生了外网访问办公室服务器的需求，研究配置 
**配置SSL：**   
根据文档[Self-signed Certificate for SSL/TLS](https://www.home-assistant.io/docs/ecosystem/certificates/tls_self_signed_certificate/)进行实验  
在本地局域网配置失败！！！  
主要是证书SSC（自签名证书）不能被信任    

**配置SSL总算成功了（仅仅对首页的安装方式有效），方法如下：**  
参考[第二种方法](https://ningyu1.github.io/site/post/51-ssl-cert/)    
生成私钥：  
`sudo openssl genrsa -out server.key 1024`  
根据私钥生成证书申请文件csr（本地IP）：   
`sudo openssl req -new -key server.key -out server.csr`  
根据私钥生成证书申请文件csr（服务器IP）：   
`sudo openssl req -new -key server.key -out server-g.csr`   
私钥对证书申请进行签名从而生成证书（本地IP）：   
`sudo openssl x509 -req -in server.csr -out server.crt -signkey server.key -days 3650`  
私钥对证书申请进行签名从而生成证书（服务器IP）：   
`sudo openssl x509 -req -in server-g.csr -out server-g.crt -signkey server.key -days 3650`    
在iPhone上安装了为本地服务器和外部服务器IP生成的证书（无需申请域名）  
configuration.yaml文件加入以下语句(必须按此顺序，否则iPhone不能连接外部server_ip)：

<pre>http:
  base_url: https://server_ip:443
  ssl_certificate: ~/.homeassistant/server.crt
  ssl_certificate: ~/.homeassistant/server-g.crt
  ssl_key: ~/.homeassistant/server.key
</pre>  
  
以上证书只能在iOS上使用，PC上Chrome无效。  

 

**配置外部访问（域名或内部IP）  FRP成功SSH/WEB内网服务器！**   
**配置DuckDNS**[DuckDNS](https://www.home-assistant.io/addons/duckdns/) 局域网内部服务器运行成功测试OK，但最终配置失败了！  

**配置FRP**，参考[配置FRP](https://www.jianshu.com/p/00c79df1aaf0) ，这次成功了！  

下载frp到服务器    
`wget https://github.com/fatedier/frp/releases/download/v0.25.0/frp_0.25.0_linux_amd64.tar.gz  `  
`tar xzvf frp_0.25.0_linux_amd64.tar.gz`      
`mv frp_0.25.0_linux_amd64 frp`    
在服务器启动frps  
`cd frp`    
`cat frps.ini`  
可以自己修改frps.ini 的 bind_port = 7000  
`./frps -c ./frps.ini`  

下载frp到本地局域网服务器
`wget https://github.com/fatedier/frp/releases/download/v0.25.0/frp_0.25.0_linux_amd64.tar.gz  `    
`tar xzvf frp_0.25.0_linux_amd64.tar.gz`        
`mv frp_0.25.0_linux_amd64 frp`   
修改客户端的配置文件frpc.ini      
`server_addr = xxx.xxx.xxx.xxx`  
`server_port = 7000`  

`[ssh]`  
`type = tcp`  
`local_ip = xxx.xxx.xxx.xxx`  
`local_port = 22`  
`remote_port = 6000`  

启动客户端  
`./frpc -c ./frpc.ini`      
在任意联网终端输入  
`ssh -oPort=6000 usr(local_lan_server_usr)@your_web_server_ip`    


最终配置文件：  
注意要监听80/443端口必须以root用户名义启动  
外网服务器： (注意：终于搞清楚了，vhost_http_port / vhost_https_port只能分别指定一个端口) 
<pre>[common]
privilege_token = 12345678
bind_port = 7000  
bind_port = 80
vhost_https_port = 443
</pre>  

局域网服务器：  (注意：local_port必须指定，且必须区分子/域名，也就是一个指定的本地端口对应一个子/域名)
<pre>[common]
privilege_token = 12345678
server_addr = www_server_ip
server_port = 7000

[ssh]
type = tcp
local_ip = local_server_ip
local_port = 22
remote_port = 5000

[web]
type = https
local_ip = local_server_ip
local_port = 443
custom_domains = www_server_ip
</pre>

  
### 3,再议SSL  
这次研究letsencrypt  
https://letsencrypt.org/  
[certbot](https://certbot.eff.org/)   

<pre>Creating virtual environment...
Installing Python packages...
Installation succeeded.
<font color="#CC0000">The standalone specific supported challenges flag is deprecated. Please use the --preferred-challenges flag instead.</font>
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf. You must
agree in order to register with the ACME server at
https://acme-v02.api.letsencrypt.org/directory
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(A)gree/(C)ancel: a

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Would you be willing to share your email address with the Electronic Frontier
Foundation, a founding partner of the Let&apos;s Encrypt project and the non-profit
organization that develops Certbot? We&apos;d like to send you email about our work
encrypting the web, EFF news, campaigns, and ways to support digital freedom.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: y
Obtaining a new certificate
Performing the following challenges:
http-01 challenge for www.your_domain.com
Waiting for verification...
Cleaning up challenges

<b>IMPORTANT NOTES:</b>
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/www.your_domain.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/www.your_domain.com/privkey.pem
   Your cert will expire on 2019-06-19. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot-auto
   again. To non-interactively renew *all* of your certificates, run
   &quot;certbot-auto renew&quot;
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let&apos;s Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
</pre>
   
  
修改private-key权限，否则无法从外网服务器拷贝到本地服务器    
`chmod 400 ~/.ssh/[KEY_FILENAME]`     

-rw------- (600)      只有拥有者有读写权限。  
-rw-r--r-- (644)      只有拥有者有读写权限；而属组用户和其他用户只有读权限。  
-rwx------ (700)      只有拥有者有读、写、执行权限。  
-rwxr-xr-x (755)      拥有者有读、写、执行权限；而属组用户和其他用户只有读、执行权限。  
-rwx--x--x (711)      拥有者有读、写、执行权限；而属组用户和其他用户只有执行权限。  
-rw-rw-rw- (666)      所有用户都有文件读、写权限。  
-rwxrwxrwx (777)      所有用户都有读、写、执行权限。   
  
---------------------   

以上证书是在外网服务器生成，fetch安装后，浏览器都正常了，但是生成的证书在iOS上home assistant APP不能用？待研究(要安装3份*.pem证书到iPhone就可以了)    
  
在局域网内部服务器配置时提示80端口被占用，查询解决 `sudo /etc/init.d/apache2 stop`  
<pre>sudo netstat -tlnp|grep 80
tcp6       0      0 :::<font color="#EF2929"><b>80</b></font>                   :::*                    LISTEN      17116/apache2   </pre>    
  
<pre>sudo /etc/init.d/apache2 stop
</pre>  
  
局域网内部服务器错误提示：
<pre><b>IMPORTANT NOTES:</b>
 - The following errors were reported by the server:

   Domain: www.your_domain.com
   Type:   connection
   Detail: Fetching
   http://www.your_domain.com/.well-known/acme-challenge/wy4ScaEcNu0YXfuqQu4x96JVPlVPOHdp6HRVT9a9oNw:
   Connection refused
</pre>   

开启一个临时web测试  
`python -m SimpleHTTPServer 8080`  
  
查看开放的端口：  
`nmap 127.0.0.1`  
<pre>Starting Nmap 7.70 ( https://nmap.org ) at 2019-03-22 16:21 CST  
Nmap scan report for localhost (127.0.0.1)  
Host is up (0.000054s latency).  
Not shown: 995 closed ports  
PORT    STATE SERVICE  
22/tcp  open  ssh  
80/tcp  open  http  
139/tcp open  netbios-ssn  
445/tcp open  microsoft-ds  
631/tcp open  ipp  
</pre>  

  
临时打开制定的端口，重启服务器后会关闭  
sudo iptables -I INPUT -p tcp --dport 443 -j ACCEPT  
sudo iptables-save
   
  
## 重新生成和更新证书： 
生成证书（加上--dry-run测试）：  
sudo ./certbot-auto certonly --standalone --preferred-challenges http-01 --email xxx@gmail.com -d www.xxx.pub --dry-run  
  
./certbot-auto has insecure permissions!   
To learn how to fix them, visit https://community.letsencrypt.org/t/certbot-auto-deployment-best-practices/91979/
Saving debug log to /var/log/letsencrypt/letsencrypt.log   
Plugins selected: Authenticator standalone, Installer None
Cert not due for renewal, but simulating renewal for dry run
Renewing an existing certificate   
   
IMPORTANT NOTES:   
 - The dry run was successful.   
  
更新证书：  
sudo ./certbot-auto renew --dry-run

### 1）SSH登陆服务器  
`ssh -i ~/.ssh/xxx-key usr@server_ip_addr`  
`cd ./certbot`    
关闭占用80端口的frp  
`sudo ./certbot-auto certonly --standalone --preferred-challenges http-01 --email xxx@gmail.com -d www.xxx.pub --dry-run`    
<pre><b>IMPORTANT NOTES:</b>
- The dry run was successful.</b></pre>  
`sudo ./certbot-auto certonly --standalone --preferred-challenges http-01 --email xxx@gmail.com -d www.xxx.pub `     
  
<pre>./certbot-auto has insecure permissions!
To learn how to fix them, visit https://community.letsencrypt.org/t/certbot-auto-deployment-best-practices/91979/
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None
Cert not yet due for renewal

You have an existing certificate that has exactly the same domains or certificate name you requested and isn&apos;t close to expiry.
(ref: /etc/letsencrypt/renewal/www.xxx.pub.conf)

What would you like to do?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
1: Keep the existing certificate for now
2: Renew &amp; replace the cert (limit ~5 per 7 days)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Select the appropriate number [1-2] then [enter] (press &apos;c&apos; to cancel): 2
Renewing an existing certificate
Performing the following challenges:
http-01 challenge for www.xxx.pub
Waiting for verification...
Cleaning up challenges

<b>IMPORTANT NOTES:</b>
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/www.xxx.pub/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/www.xxx.pub/privkey.pem
   Your cert will expire on 2019-08-03. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot-auto
   again. To non-interactively renew *all* of your certificates, run
   &quot;certbot-auto renew&quot;
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let&apos;s Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
</pre>    
  
90天以后运行如下指令：  
`sudo ./certbot-auto renew` 

复制更新的*.pem，  
`sudo cp /etc/letsencrypt/live/www.xxx.pub/*.pem ./certbot/`    
修改权限  
`sudo chmod 777 *.pem`    
### 2）复制到本地服务器再更改权限  
`sudo scp -i ~/.ssh/xxx-s-key usr@server_ip:~/certbot/*.pem ~/ssl-s/`  
<pre>Enter passphrase for key &apos;/home/xxx-s/.ssh/xxx-s-key&apos;: 
cert.pem                                                                                                  100% 1915    38.9KB/s   00:00    
chain.pem                                                                                                 100% 1647    34.8KB/s   00:00    
fullchain.pem                                                                                             100% 3562    74.9KB/s   00:00    
privkey.pem                                                                                               100% 1708    34.8KB/s   00:00</pre>
   
`sudo chmod 400 *.pem`   
手动更新完成！  
### 3）查询证书期限  
`sudo ssl-cert-check -b -c /home/homeassistant/.homeassistant/ssl/cert.pem | awk '{ print $NF }'`    
90  
如果没有ssl-cert-check需要安装  
`$ sudo apt-get update`  
`$ sudo apt-get install ssl-cert-check`


  


