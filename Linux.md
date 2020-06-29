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