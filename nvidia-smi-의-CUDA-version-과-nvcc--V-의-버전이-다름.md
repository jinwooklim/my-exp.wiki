nvidia-smi 의 CUDA version 과 nvcc -V 의 버전이 달라서 몇가지 찾아보았다.

1. nvidia-smi 에서 표시되는 CUDA version은 설치된 NVIDIA driver가 표기된 CUDA version 까지 호환을 지원한다는 뜻.
https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html

2. nvcc -V 을 이용했을 때 설치된 CUDA와 다를 경우  

`~/.bashrc` 에 아래 추가.  
`export CUDA_HOME=/usr/local/cuda`  
`export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}`  
`export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}`  

