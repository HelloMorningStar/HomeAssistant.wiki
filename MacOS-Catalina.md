### 从Mojave升级到Catalina，目前苹果这个链接还可以用[获取 macOS Catalina](https://itunes.apple.com/cn/app/macos-catalina/id1466841314?ls=1&mt=12)  


1, 呼出新截图/录屏工具的快捷键是 「Cmd + Shift + 5」  
2, 切换地图，国内地图必须用高德。方法是关闭wifi，只连接国内的网络，然后再打开wifi就可以了  
3, 一键开启hidpi，参考[https://github.com/xzhih/one-key-hidpi](https://github.com/xzhih/one-key-hidpi) ，要眼睛看起来舒服，只能把27寸的2k屏作为1080屏使用；我估计32寸4k屏用iMac可能会好很多。（2020-04-18，今日可以继续这个话题）intel HD4400太老了，猫屎驱动不了4K（27'）。修改配置如图：
 ![](https://github.com/HelloMorningStar/add_pic/blob/master/Screen%20Shot%202020-04-18%20at%2011.59.19%20PM.png) 
4K屏幕上看到了特别清晰的文字，但是 chrome/skype等均无法使用，随后还是放弃了这种方法。  
4, 安装gedit(别安装了，意义不大，还是在linux下用gedit更合适) [参考](https://jee-appy.blogspot.com/2017/10/install-gedit-using-brew-for-mac.html)  
<pre>
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null
brew install gedit
</pre>  
5,finder查看隐藏文件夹 cmd + shift + .    
6,macOS Catalina 10.15隐藏/关闭更新通知   
<pre>
依次打开 启动台-其他-终端，输入以下神秘代码，Enter后输入用户密码即可
sudo softwareupdate --ignore "macOS Catalina"
将来要是想开了，又想更新了，再次输入以下神秘代码即可
sudo softwareupdate --reset-ignored</pre>
  
7,参考向系统文件夹写入 https://imacos.top/2019/10/09/1139-2/   
sudo mount -uw /  
killall Finder  

修复wifi  
https://kozyatnikov.com/mac-os-x-catalina-wifi-not-working-fix  


sudo cp /Users/mio/Desktop/Icons.plist /System/Library/Displays/Contents/Resources/Overrides/  
sudo cp -r /Users/mio/Desktop/DisplayVendorID-5a63 /System/Library/Displays/Contents/Resources/Overrides/ 
8,强制使用核显： sudo pmset -a GPUSwitch 0 
<pre>
0 - 强制使用核显
1 - 强制使用独显（相当于在偏好设置-效能 里去掉自动切换显卡这个选项）
2 - 自动切换显卡</pre>   
9,使用Rx560显卡CLOVER配置  
boot nv_disable=1  
graphics 勾选radeondeinit  
10,clover启动界面调出隐藏的其它项目按F3  
修改clover启动界面  
1）在tools选择Generate Config生成列表查询启动项目名称  
2）在sections选择Gui并在Hide Volume添加需要隐藏项目的名称  
11,mount efi   "sudo diskutil mount disk0s1"  
12,休眠后不能唤醒，把鼠标到usb插孔更换一下试一试，或许可以解决这个问题