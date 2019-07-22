https://medium.com/@kewshka/sketchup-pro-2018-on-ubuntu-18-04-bionic-9b33a7986850  
  
install [winehq](https://forum.winehq.org/viewtopic.php?f=8&t=31605)  

sudo dpkg --add-architecture i386   
sudo apt clean  
sudo apt update -m  
sudo dpkg --configure -a  
sudo apt install -f  
sudo apt dist-upgrade  
....answer y and Y  
  
sudo wget -nc https://dl.winehq.org/wine-builds/winehq.key  
sudo apt-key add winehq.key  
  
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'   
  
sudo add-apt-repository universe  
  
sudo apt update  
sudo apt install wine-stable  
....answer y  
sudo apt update  
  
以上安装后会提示wine不存在，[参考](https://askubuntu.com/questions/910536/wine-command-not-found)输入以下命令    
sudo apt install wine-stable winetricks  
测试可行 
 
Don't do that