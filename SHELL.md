# 文本处理(text processing)
## 常用文本操作
command | function | example  
-|-|-
head | 显示开头几行 | head -20 filename
tail | 显示末尾几行 | head -20 filename
cut | 显示每行中的某些区域 | cut -f1,7 -d: /etc/passwd
colrm | 从标准输入中删除几列 | colrm 8 20 file2
paste | 横向连接文件 | paste file1 file2
diff | 比较两个文件差异 | diff file1 file2
sed | 非交互方式流编辑器 | sed "s/red/green/g" filename
grep | 在文件中按模式查找 | grep "^[a-zA-Z]" filename
awk | 在⽂件中查找并处理模式 | awk '{print $1 $1}' filename
uniq | 去掉⽂件中重复⾏ | uniq file1 file2
common | 显示两有序文件的公共和非公共⾏ | comm file1 file2
wc | 统计文件的字符数、词数和⾏数 | wc filename
nl | 给⽂件加上行号 | nl file1 >file2

## Split
awk 'NR%2' file  
awk '!(NR%2)' file  
awk 'NR%3==1' file  
awk 'NR%3==2' file  
awk 'NR%3==0' file  

# 文件/路径(file/directory)
## 常用
### 目录
command | function | example  
-|-|-  
mkdir | 创建目录 | mkdir dirname
rmkdir | 删除目录 | rmdir dirname
mvdir | 移动或重命名 | mvdir dir1 dir2
cd | 改变当前目录 | cd dirname
pwd | 显示当前路径 | pwd
ls | 显示路径内容 | ls dirname
dircmp | 比较两个目录内容 | dircmp dir1 dir2

### 文件
command | function | example  
-|-|-  
cat | 显示或连接文件 | cat filename
pg | 分页格式化显示文件内容 | pg filename
more | 分屏显示文件内容 | more filename
od | 显示非文本文件内容 | od -c filename
cp | 复制文件或目录 | cp file1 file2
rm | 删除文件或目录 | rm filename
mv | 改变文件名或路径 | mv file1 file2
ln | 连接文件 | ln -s file1 file2
find | 使用匹配表达式查找文件 | find . -name "*.c" -print
file | 显示文件类型 | file filename
open | 使用默认程序打开文件 | open filename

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
Directory:   
scp -r /path/local_filename usr@server:/path   

# 权限/进程/其他
## 权限
command | function | example  
-|-|- 
passwd | 修改密码 | passwd
chmod | 改变文件或目录权限 | chmod ug+x filename
umask | 定义创建文件的权限掩码 | umask 027
chown | 改变文件或目录的属主 | chown newowner filename
chgrp | 改变文件或目录的所属组 | chgrp staff filename
xlock | 给终端上锁 | xlock -remote

## 进程
command | function | example  
-|-|-
ps | 显示进程当前状态 | ps u
kill | 终止进程 | kill -9 30142
nice | 改变待执⾏行行命令的优先级 | nice cc -c *.c
renice | 改变已运⾏行行进程的优先级 | renice +20 32768

## 时间
command | function | example  
-|-|-
date | 系统当前日期时间 | date
cal | 日历 | cal 8 2019
time | 统计程序执行时间 | time a.out

## 其他
command | function | example  
-|-|-
uname | 显示操作系统的有关信息 | uname -a
clear | 清除屏幕或窗⼝内容 | clear
env | 显示当前所有设置过的环境变量 | env
who | 列出当前登陆所有用户 | who
whoami | 当前操作的用户名 | whoami
tty | 显示终端名称 | tty
du | 查询磁盘使用情况 | du -k subdir
df | 显示⽂文件系统的总空间和可⽤用空间 | df /tmp
w | 显示当前系统活动的总信息 | w 