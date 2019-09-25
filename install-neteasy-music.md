网易云音乐官网下载Linux版本，然后执行安装      
`sudo gdebi netease-cloud-music_1.1.0_amd64_ubuntu.deb`    
`sudo nano /usr/share/applications/netease-cloud-music.desktop `  

修改Exec=netease-cloud-music %U 为 Exec=sudo netease-cloud-music %U


