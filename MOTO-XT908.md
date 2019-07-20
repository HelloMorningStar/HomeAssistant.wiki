## 1, CentOS 7 was installed on linux deploy   
## 2, then install python >3.4    
sudo yum update       
yum install gcc  
cd /usr/src  
wget https://www.python.org/ftp/python/3.5.6/Python-3.5.6.tgz       
tar xzf Python-3.5.6.tgz  
cd Python-3.5.6  
./configure --enable-optimizations  
make altinstall  
rm Python-3.5.6.tgz  
python3.5 -V  
