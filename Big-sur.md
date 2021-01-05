1. Big Sur安装成功，上图：  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screen%20Shot%202020-12-03%20at%208.14.40%20PM.png)
  
配置比较低端DELL 3020：  
CPU: Intel HASSWELL i3  
GPU: RX 560   
 
安装的关键是要Clover5126，在BIOS禁止iGPU，可以使用之前配置config.plist  
使用还算比较流畅，iMove也可以4K剪辑。Big Sur系统安装在固态U盘（USB3.0），Catalina保留在内置的固态硬盘，光驱拆除安装了一个机械硬盘存放数据，目前使用感觉速度方面两者没有太大区别。  
![](https://github.com/HelloMorningStar/add_pic/blob/master/IMG_3286.HEIC)  
![](https://github.com/HelloMorningStar/add_pic/blob/master/IMG_3287.HEIC)


关闭chrome硬件加速
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --disable-gpu  
制作usb安装盘：    
sudo /Applications/Install\ macOS\ Big\ Sur.app/Contents/Resources/createinstallmedia --volume /Volumes/USB --nointeraction  
