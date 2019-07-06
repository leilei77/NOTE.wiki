# 文本处理(text processing)
## Split
awk 'NR%2' file  
awk '!(NR%2)' file  
awk 'NR%3==1' file  
awk 'NR%3==2' file  
awk 'NR%3==0' file  

# 文件/路径(file/directory)
## 常用 
command | function | example  
-|-|-  
mkdir | 创建目录 | mkdir dirname
rmkdir | 删除目录 | rmdir dirname

## 移动硬盘路径(Get into Mobile HD) 
cd ../  
cd ../  
cd volumes  
ls then you can see Mobile HD files 

## 压缩/解压缩(zip/unzip)
1. tar.gz  
tar -zcvf xxxx.tar.gz directory 
tar -zxvf xxxx.tar.gz 
2. tar.bz2  
tar -jcvf xxxx.tar.bz2 directory 
tar -jxvf xxxx.tar.bz2 
3. tar.xz  
tar -Jcvf xxxx.tar.xz directory 
tar -Jxvf xxxx.tar.xz 
4. tar  
tar -cvf xxxx.tar directory 
tar -xvf xxxx.tar 
5. zip  
zip -r xxxx.zip directory 
unzip xxxx.zip 
 
c: create new tar file  
v: verbose  
f: filename  
x: extract(unzip)  
z: gz  
j: bz2  
J: xz 

# 服务器/文件传输(server/file transfer)
## scp 文件传输
1. Download  
File: 
scp usr@server:/path/filename /path/local_destination 
Directory: 
scp -r usr@server:/path/filename /path/local_destination
2. Upload  
File: 
scp /path/local_filename usr@server:/path 
File: 
scp -r /path/local_filename usr@server:/path 