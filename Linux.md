# conda 
## 退回到之前版本
conda list --revision 

conda install --rev X  


# Server
## gpustat
watch --color -n1 gpustat -cpu 


# 给虚拟环境指定cuda版本
mkdir ~/anaconda3/envs/xxxx/etc/conda/activate.d vi ~/anaconda3/envs/xxxx/etc/conda/activate.d/activate.sh

ORIGINAL_CUDA_HOME=$CUDA_HOME ORIGINAL_LD_LIBRARY_PATH=$LD_LIBRARY_PATH export CUDA_HOME=/opt/NVIDIA/cuda-9.0/lib64 export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$CUDA_HOME/lib64

:wq

mkdir ~/anaconda3/envs/xxxx/etc/conda/deactivate.d vi ~/anaconda3/envs/xxxx/etc/conda/deactivate.d/deactivate.sh

export CUDA_HOME=$ORIGINAL_CUDA_HOME export LD_LIBRARY_PATH=$ORIGINAL_LD_LIBRARY_PATH unset ORIGINAL_CUDA_HOME unset ORIGINAL_LD_LIBRARY_PATH

:wq

echo $CUDA_HOME


# 指定gcc版本
作者：人生苦短及时行乐
链接：https://www.zhihu.com/question/56272908/answer/1471772171
来源：知乎
著作权归作者所有。

$ conda create -n mmdetection python=3.7     
新建环境mmdetection$ conda activate mmdetection$  
conda install -c conda-forge gcc_impl_linux-64     
安装最新gcc$ gcc -v     
提示gcc版本还是4.8.5在anconda3/envs/mmdetection下搜索刚刚安装的gcc的路径，在bin里没有，我是在libexec/gcc/x8664=condacos6-linux-gnu/7.3.0/gcc 找到，然后链接文件$  
ln -s /home/user_name/anconda3/envs/mmdeteciton/libexec/gcc/x8664=condacos6-linux-gnu/7.3.0/gcc /home/user_name/anconda3/envs/mmdeteciton/bin/gcc$ conda install gcc_linux-64$  
conda deactivate$  
conda activate mmdetection$  
gcc -v  提示gcc版本7.3.0 

# 时间戳  
查看时间戳： 
stat file   
修改时间戳到系统时间： 
find /your/dir -type f -exec touch {} +   
修改时间戳到三天前：    
touch -d "3 days ago" file  
linux时间同步：  
https://www.cnblogs.com/pipci/p/12833228.html  


# 非sudo源码安装配置环境变量  
$ ./configure --prefix=/home/usr/.local --enable-checking=release --enable-languages=c,c++ --disable-multilib  
$ make -j4  
$ make clean all && make  

终端export  
$ export PATH=/home/usr/.local/bin:$PATH  
修改/etc/profile，全部用户  
$ export PATH=/home/usr/.local/bin:$PATH  
$ source /etc/profile  
修改.bashrc或者修改bash_profile, 当前用户  
$ export PATH=/home/usr/.local/bin:$PATH  
$ source /.bashrc  

https://hpzhao.github.io/2016/07/19/非root权限源码安装GCC/  

# 语言  
用perl的时候报如下的错： 
perl: warning: Falling back to the standard locale ("C").  
perl: warning: Setting locale failed.  
perl: warning: Please check that your locale settings:  

vim ~/.bashrc  
加上  
export LANGUAGE="en_US.UTF-8"  
export LANG=en_US:zh_CN.UTF-8  
export LC_ALL=C  

source ~/.bashrc  

# bashrc和bash_profile突然清空
1. 修改~/.bashrc 解决用conda的问题  
vim ~/.bashrc  
export PATH=$PATH:/home/usrname/anaconda3/bin
source ~/.bashrc

2. 修改~/.bash_profile 解决ssh登陆之后需要重新source ~/.bashrc的问题  
if [ -s ~/.bashrc ]; then  
source ~/.bashrc;  
fi  

# 查看一级目录大小  
du -lh –max-depth=1  
或者  
du -sh *  
