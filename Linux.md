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