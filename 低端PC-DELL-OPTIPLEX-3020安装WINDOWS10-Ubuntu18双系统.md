## DELL-OPTIPLEX-3020 2016年版本  
### 原配：  
intel i3  
128G SSD （三星，读取速度只有350M，写入速度只有150M）  
8G DDR3  
机箱电源：只有240W  
原装Linux操作系统（忘记是什么linux了？非ubuntu,这个型号dell和ubuntu官网没有官方认证的版本）  
Windows10免费的时候升级成了win10正版，dell和联想官方网站驱动比较齐全，这也是品牌电脑的优势，升级很顺利，系统一直运行稳定，机器很安静  
### 改装：  
拆除光驱，购买了一根SATA电源线（一拖二）自己加装250G废弃台式机7200转的HDD  

### 安装双系统：  
DELL官网有说明，教怎样安装双系统？  毕竟不是ubuntu18认证的机型，也有不少坑
以前也不关心电脑硬件配置，BIOS设置等。  
由于要安装双系统所以略微了解了一下，查了一下，发现用了这么多年居然是落后的BIOS引导和MBR硬盘格式，借系统调整将BIOS改为EFI引导，硬盘利用win10自带命令转换成了GPT格式

Windows10和UBUNTU18 开机都在10S以内，感觉Ubuntu18可能只有5s(反正都快得没有必要去关心它们的开机时间)，两套系统使用起来也很流畅和稳定  
_i3的集成显卡，Windows10下用sketchup/autoCAD/Photoshop很流畅；我不玩游戏，所以不关心游戏性能；后续有空可以安装一个驱动齐全的低功耗显卡试一试_

以下具体安装说明：
（记录一下还是有必要的，未完，等有空再写记录）  

### 双系统时间不同步问题：    
`sudo apt-get install ntpdate`    
`sudo ntpdate time.windows.com  `  
`sudo hwclock --localtime --systohc  `  
`reboot  `  
  
今日win10升级搞坏了Ubuntu EFI引导，修复方法如下。     

![](https://github.com/HelloMorningStar/add_pic/blob/master/854FF26D-0097-4378-8582-C2F80DAD4214.png)  
  
前面废话太多，下面... 

## 重新规划一下系统  
随着智能化家居学习渐入佳境，准备把手里的两台DELL 3020重新规划一下。  
1）首先是用于homeassistant服务器的那台PC：  
系统有128G SSD全部分配给了WIN10和UBUNTU 18。自己拆除光驱加装了一块闲置已久的250G HDD笔记本硬盘（安装了UBUNTU 18），随着homeassistant的长期使用，SSD寿命短作为服务器硬盘不划算，决定把homeassistant系统迁移至HDD上。  
2）另外一台同样配置的电脑主要作为终端和工作电脑，准备在PCIe插槽加装NVME硬盘。  

### 开始迁移
sudo cp -Rf /home/homeassistant /dist_dir   
sudo cp -Rf ~/frp /dist_dir  
运行一次hass，把hass升级为相同的版本（有些components库可能不一样），删除数据库home-assistant_v2.db（因为会不断报错，删除后系统会重新建立数据库） 
把hass和frp设置为随系统启动服务，迁移工作完成。

20190430，在工作电脑上安装了第三个系统，还是Ubuntu，不知道会不会影响以前的两个系统，忐忑不安……