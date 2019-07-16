# MQ135
![](https://github.com/HelloMorningStar/add_pic/blob/master/MQ135.jpg)  
接线图（按此图我失败了，后续我修改了连接方式可以用tasmota显示MQ135 DO输出的状态）  
![](https://github.com/HelloMorningStar/add_pic/blob/master/esp8266_gas_sensor.png?raw=true)    
  
### MQ-135传感器简介：  
MQ135气体传感器所使用的气敏材料是在清洁空气中电导率较低的二氧化锡(SnO2)。当传感器所处环境中存
在污染气体时，传感器的电导率随空气中污染气体浓度的增加而增大。使用简单的电路即可将电导率的变
化转换为与该气体浓度相对应的输出信号。  
MQ135传感器对氨气、硫化物、苯系蒸汽的灵敏度高，对烟雾和其它有害的监测也很理想。这种传感器可检
测多种有害气体，是一款适合多种应用的低成本传感器。  
**模块应用：** 
用于家庭、环境的有害气体探测装置，适宜于氨气、芳族化合物、硫化物、苯系蒸汽、烟雾等气体有害气体的探测,气体敏感元件测试浓度范围：10 to 1000ppm  
**模块特色：**  
1、采用优质双面板设计，具有电源指示和TTL信号输出指示；  
2、具有DO开关信号（TTL）输出和AO模拟信号输出；  
3、TTL输出有效信号为低电平。（当输出低电平时信号灯亮，可直接接单片机或继电器模块）  
4、模拟量输出的电压，浓度越高电压越高。  
5、对空气质量，有害气体检测有较好的灵敏度。  
6、有四个螺丝孔便于定位；  
7、产品外形尺寸：32(L)*20(W)*22(H)  
8、具有长期的使用寿命和可靠的稳定性  
9、快速的响应恢复特性  
**电气性能：**   
输入电压：DC5V 功耗（电流）：150mA  
DO输出：TTL数字量0和1（0.1和5V）  
AO输出：0.1-0.3V（相对无污染），最高浓度电压4V左右  
特别提醒：传感器通电后，需要预热20S左右，测量的数据才稳定，传感器发热属于正常现象，因为内部有电热丝，如果烫手就不正常了。  
**接线方式：**  
1、VCC:接电源正极(5V)  
2、GND:接电源负极  
3、DO:TTL开关信号输出  
4、AO:模拟信号输出     
  
# 参考浓度可通过蓝色电位器调节,顺时针旋转参考浓度降低，逆时针旋转，参考浓度升高   
   
![](https://github.com/HelloMorningStar/private/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190716105739.jpg)
上图为对酒精的测试,AD值达到2.5V以上MQ135红灯亮,DO输出低电平0V
![](https://github.com/HelloMorningStar/private/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_201907161113592.jpg)  
上图为ESP01接线图，电阻为1KΩ
![](https://github.com/HelloMorningStar/private/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190716111359.jpg)  
上图接线也是可用的  
![](https://github.com/HelloMorningStar/private/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_201907161113591.jpg)  
上图为MQ135 DO输出接线到ESP01 RX，电阻为10欧姆，电容为10uF  
1）无污染气体时MQ135内部断开 DO输出高电平DO电压3.12V，ESP01 RX电压3.12V；  
2）有污染气体时MQ135内部导通，DO输出电压0V    
  
## 调试
顺时针方向调高了灵敏度，目前时AO输出电压0.080V时触发DO低电平；正常情况下AO输出电平为0.041V
  
## 最后来一张艺术照  
![](https://github.com/HelloMorningStar/private/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190716142806.jpg)  

## ESP01配置(控制继电器时，继电器设置为低电平触发)： 
![](https://github.com/HelloMorningStar/private/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20190716113402.png)  
![](https://github.com/HelloMorningStar/private/blob/master/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_201907161134021.png)

# tasmota upgrade firmware by OTA  
1) download sonoff-minimal.bin  
2) upgrade to minimal version  
3) download sonoff version which are you needed  
4) then upgrade to this version by OTA   
### All above, you'ld like to download firmware by your computer.  
