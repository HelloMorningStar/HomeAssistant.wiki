koolshare openwrt v2ray配置：  
1，V2Ray - Transparent Proxy  
Proxy mode: GFWList Proxy(default模式比较稳定，否则Google Home不可以用)原因是无法访问google云的测试帐号，而这个帐号homeassistant使用的是国内的ip  
2，Outbound 美区节点更稳定  
3，网络 -》 接口 lan口使用自定义dns服务器添加114.114.114.114/8.8.8.8/4.4.4.4/8.8.4.4  
4，网络 -》 防火墙 -》 自定义规则  
iptables -t nat -A PREROUTING -s 路由器ip/24 -p udp --dport 53 -j DNAT --to 路由器ip  
iptables -t nat -A PREROUTING -s 路由器ip/24 -p tcp --dport 53 -j DNAT --to 路由器ip  
iptables -I PREROUTING -t nat -p udp -d 8.8.4.4 --dport 53 -j REDIRECT --to-ports 1053  
iptables -I PREROUTING -t nat -p udp -d 8.8.8.8 --dport 53 -j REDIRECT --to-ports 1053  

小米r3g openwrt配置:  
iptables -t nat -A PREROUTING -p udp --dport 53 -j REDIRECT --to-ports 53   
iptables -t nat -A PREROUTING -p tcp --dport 53 -j REDIRECT --to-ports 53   

iptables -t nat -A PREROUTING -s router_ip/24 -p udp --dport 53 -j DNAT --to router_ip   
iptables -t nat -A PREROUTING -s router_ip/24 -p tcp --dport 53 -j DNAT --to touter_ip  
iptables -I PREROUTING -t nat -p udp -d 8.8.4.4 --dport 53 -j REDIRECT --to-ports 53  
iptables -I PREROUTING -t nat -p udp -d 8.8.8.8 --dport 53 -j REDIRECT --to-ports 53  