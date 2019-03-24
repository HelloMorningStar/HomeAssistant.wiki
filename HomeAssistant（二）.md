总结一下，按照首页安装方法可以支持自签名证书（功能都正常，但System Health中，virtualenv为false），按照官方网站的安装方法不支持自签名证书，必需采用Letsencrypt发布的证书。
目前Home Assistant基础设置基本都可以了,SSL证书问题也解决了，采用Letsencrypt范域名证书，iOS APP也可以支持。  
以前iOS APP出现的问题是没有安装完整3份.pem，全部安装就不会出现SSL连接问题。   
如下图，算是基础配置正常了吧？不过还是没有解决在办公室服务器上Letsencrypt certbot证书生成问题（暂时不着急解决这个问题，证书可以用3个月，只是麻烦一点需要手动去外网服务器更新和下载），目前使用的证书还是在外网服务器上生成的。
![](https://github.com/HelloMorningStar/add_pic/blob/master/8E677B25-181B-45A7-8E91-26649C09B74D.jpg)
![](https://github.com/HelloMorningStar/add_pic/blob/master/EED1B30A-3962-42A8-8094-69FB0827BDB2.jpg)
  
