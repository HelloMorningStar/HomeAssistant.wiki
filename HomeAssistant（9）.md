开了一段时间的小差，设计了一个CAT&CAT  
改用组合成本更低的模块电路替代sonoff  
先把它3D打印出来测试一下吧！  
SetchUp建立实心模型需要填充内部，用101插件修复大量未闭合曲面，还在尝试中。生成的stl文件还需要用软件验证，验证通过后才可以发出去3D打印。学会了3D打印前，stl文件用Materialise Magics 23.0 / Autodesk Netfabb Premium 2020验证。据说stp/step格式文件可以把3D打印面修改得更精细，今后有时间可以试一试。    
## ESP01S  
需要用到的引脚：   
1，3V3接FT232 RX TTL3.3V  
2，RST悬空   
3，EN悬空或者0 （|某些主板EN下拉可以悬空，要download需要处于0）    
4，TX接FT232RL RX  
5，RX接FT232RL TX  
6，GPIO 0接FT232RL GND  
7，GPIO 2接FT232RL TTL3.3V （设置为1）我下载时唯一手持接触的引线    
8，GND接FT232RL GND     
  
安信可ESP01s引脚定义图   
![](https://github.com/HelloMorningStar/add_pic/blob/master/v2-0e7ebba571078796e942ec4fe7b70ba6_hd.jpg)    
成功写入（千万不要使用面包板，杜邦线要尽量短）  
FT232RL usb ttl转换器电压输入3.3v   
flash download tools v3.6.6（[驱动下载](http://www.ftdichip.com/Drivers/VCP.htm)）设置如下：  
![](https://github.com/HelloMorningStar/add_pic/blob/master/flash_download_tool_setup.PNG)  
如果界面处于等待，可以用RST接地然后分开  
  
Relay设置，这个产品有些问题，需要自己飞线(VCC和EN短接)和删除一个电阻R2  （如果不修改直接上ESP8266 01S模块无法启动）
![](https://github.com/HelloMorningStar/add_pic/blob/master/s-l1600.jpg)  
Relay用到ESP8266 01S GPIO 0输出电平控制（当然可以定义其它端口控制，只是插座正好是GPIO 0端口对上），设置GPIO 0为Relay即可
![](https://github.com/HelloMorningStar/add_pic/blob/master/esp01.PNG)  
  
## ESP01烧firmware  
参考这篇[文档](https://www.allaboutcircuits.com/projects/update-the-firmware-in-your-esp8266-wi-fi-module/)    
![](https://github.com/HelloMorningStar/add_pic/blob/master/ESP-01_Connection_Diagram_Rev.A2.png)
以上注意，电源拉高部分全部用专用电源，串口转化器直接RX/TX两根线对ESP01比较稳定    
  
On your ESP programming setup,   
1）**press and hold** the Reset button(then turn on the power supply for esp01 ),   
2）and then **press and hold** the Flash button.   
3）**Release** the Reset button,   
4）and then **release** the Flash button.   
5）Click the START button in the Flash Download Tool GUI window.   
The download should begin, and its progress should be shown in the Flash Download Tool GUI window and the log window.  
![](https://github.com/HelloMorningStar/add_pic/blob/master/ESP01burning-sonoff.PNG)   
  
# 终结以上烧录方式，参考这张图即可  
![](https://github.com/HelloMorningStar/add_pic/blob/master/O1CN01h0DFIZ1LS4B7j5QIS_!!2922621297.jpg)    
注意共地很重要！！！  
[参考安信可文档](https://wiki.ai-thinker.com/esp_download)    

### 不忍目视的焊接水平（还好可以正常工作）  
![](https://github.com/HelloMorningStar/add_pic/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190719151607.jpg)   
这个奇葩的焊接水平，把三极管这么大的焊盘的铜皮给焊没了:(
![](https://github.com/HelloMorningStar/add_pic/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190719151621.jpg)
    
## 山寨esp12f and esp01s in shenzhen    
 
![](https://github.com/HelloMorningStar/add_pic/blob/master/Skype_Picture_2019_10_14T08_49_20_344Z.jpeg)    
![](https://github.com/HelloMorningStar/add_pic/blob/master/Skype_Picture_2019_10_14T08_49_24_496Z.jpeg)   
this 山寨model esp12f is better than 安信可esp12f, just pay attention to the voltage is 5v on VCC. it can be download tasmota firmware into 山寨esp12f and esp01s successfully.