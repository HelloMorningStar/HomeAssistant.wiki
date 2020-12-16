0. 卸载旧版本Office  
1. 下载Office Deployment Tool (ODT)  
从官网下载部署工具，并执行此程序  
[Office Deployment Tool Download](https://www.microsoft.com/en-us/download/details.aspx?id=49117)  
执行后，会输出4个文件：configuration-Office365-x64.xml、configuration-Office365-x86.xml、configuration-Office2019Enterprise.xml、setup.exe。其中configuration-***.xml 只是示例文件而已，后文我们会创建属于我们自己的configuration.xml。    
2. 访问[访问office官方网站](https://config.office.com/)并按照微软提示操作  
3. 从微软下载并安装  
将上文的xml文件存放在与setup.exe相同的目录  
下载：管理员权限命令行执行 setup /download configuration.xml  
安装：管理员权限命令行执行 setup /configure configuration.xml  
4. 激活  （Office Professional Plus 2019：NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP   office visio2019: 9BGNQ-K37YR-RQHF2-38RQ3-7VCBB）  
利用微软官方提供的GVLK，参考[微软官网](https://docs.microsoft.com/zh-cn/deployoffice/vlactivation/gvlks)
命令行激活：    
cd /d "%ProgramFiles%\Microsoft Office\Office16" #进入office的安装目录，目录可通过开始菜单或桌面的快捷方式，右键，“打开文件所在位置”，找到。  
cscript ospp.vbs /sethst:kms.address.org #设置KMS服务器  
cscript ospp.vbs /act #立即激活   
cscript ospp.vbs /dstatus #查看激活状态  
5. 如果要更改安装路径  
![](https://github.com/HelloMorningStar/add_pic/blob/master/20180622142211751.png)  
安装完成后重新启动，并将注册表修改回默认值 
注意：应用程序图标的属性 - 快捷方式 需要修改为实际安装的路径     
6. deploy kms-server on rapberry 3b    
<pre>
wget https://github.com/Wind4/vlmcsd/releases/download/svn1112/binaries.tar.gz   
tar -zxvf binaries.tar.gz  
cd ~/binaries/Linux/arm/little-endian/static   
./vlmcsdmulti-armelv7-bcm47xx_53xx-openwrt-musl-static vlmcsd      
ps aux | grep vlmcsd   
</pre>  
if you can see these two rows, you start KMS server successfuly     
ubuntu   29121  0.0  0.0    276    36 ?        S    14:34   0:00 ./vlmcsdmulti-armelv7-bcm47xx_53xx-openwrt-musl-static vlmcsd    
   
ubuntu   29123  0.0  0.0   6060   660 pts/0    S+   14:34   0:00 grep --color=auto vlmcsd     
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-09-27%2013-48-47.png)
 
7. deploy kms-server on ubuntu18 x86server
<pre>
wget https://github.com/Wind4/vlmcsd/releases/download/svn1112/binaries.tar.gz   
tar -zxvf binaries.tar.gz   
cd binaries/Linux/intel/static  
./vlmcsdmulti-x64-musl-static vlmcsd   
ps aux | grep vlmcsd   
</pre>  
  
9. activate windows 10  
<pre>
slmgr.vbs /upk   #delet old s/n
slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX   
slmgr /skms kms-ip-address  
slmgr /ato  
</pre>
