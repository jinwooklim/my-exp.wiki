## CUDA Version
`$ cat /usr/local/cuda/version.txt`  
`CUDA Version 10.1.243`  

## CUDNN Version
`$ cat /usr/include/cudnn.h | grep -E "CUDNN_MAJOR|CUDNN_MINOR|CUDNN_PATCHLEVEL"`  
`#define CUDNN_MAJOR 7`  
`#define CUDNN_MINOR 6`  
`#define CUDNN_PATCHLEVEL 5`  
`#define CUDNN_VERSION (CUDNN_MAJOR * 1000 + CUDNN_MINOR * 100 + CUDNN_PATCHLEVEL)`  
