make a pub-key at first. 
use command "cat ~/.ssh/android-key.pub" to get "ssh-rsa xxxxxxxxxxxxxxxxxxxxxxxxxx username" at local computer          
copy pub_key like "ssh-rsa xxxxxxxxxxxxxxxxxxxxxxxxxx username" to server Metadate "SSH keys"    
use command "ssh -i ~/.ssh/android-key username@server_ip" to access server    