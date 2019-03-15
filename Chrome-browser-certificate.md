如下命令：  

`sudo openssl req -sha256 -newkey rsa:2048 -nodes -keyout  doublecat.key -x509 -days 3650 -out  doublecat.crt -config ~/.homeassistant/ssl/openssl.cnf -extensions v3_req`  
  
生成了doublecat.crt  doublecat.key     
  
转化成pfx  
`openssl pkcs12 -inkey  doublecat.key -in  doublecat.crt -export -out  doublecat.pfx` 


