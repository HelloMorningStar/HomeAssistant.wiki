## 1, need two homeassistant servers if you can't access to your https homeassistant server through your ipad  
1) https server is just serive for your location service and use ios homeassistant APP control from outside   
2) usually http server used at home and you can cotrol it through homekit if you are staying outside  
3) two servers can backup for each other(manual backup), and you can try to program new functions in one server can't affect your autohome    
  
## 2, planning two servers    
1) http server   
`sudo gedit configuration.yaml`      
open homekit in http server
<pre>   
discovery:
  ignore:
    - yeelight
#    - xiaomi_gw
#    - homekit
  enable:
    - homekit
    - xiaomi_gw  
</pre>
  
  