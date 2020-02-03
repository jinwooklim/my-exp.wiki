출처 : https://hiseon.me/linux/ubuntu/cuda-install/


1. 패키지 리스트 추가

현재 NVIDIA 공식 Repository에서 지원되는 배포판 종류는 우분투 16.04, 17.04, 17.10, 18.04, 18.10 등 입니다. 이 배포판에 해당되는 우분투 버전을 사용하고 계신경우, 아래의 공통 명령어로 패키지 리스트를 추가 하실 수 있습니다.

먼저 아래의 명령어로 현재 사용하고 계신, 우분투 배포판 버전을 확인합니다.

`$ release="ubuntu"$(lsb_release -sr | sed -e "s/\.//g")`
`$ echo $release`

만약 우분투 18.04 일 경우, ubuntu1804 와 같은 내용이 출력되고, 16.04일경우 ubuntu1604 내용이 출력되게 됩니다.

위의 명령어로 배포판 이름이 $release 변수에 저장되게 되고, 아래의 명령어에서 해당 Repository로 추가될 수 있도록 사용됩니다. 따라서, 꼭 위의 명령어를 실행 후 아래의 명령어로 Repository를 추가합니다.

`$ sudo apt install sudo gnupg`
`$ sudo apt-key adv --fetch-keys "http://developer.download.nvidia.com/compute/cuda/repos/"$release"/x86_64/7fa2af80.pub"`
`$ sudo sh -c 'echo "deb http://developer.download.nvidia.com/compute/cuda/repos/'$release'/x86_64 /" > /etc/apt/sources.list.d/nvidia-cuda.list'`
`$ sudo sh -c 'echo "deb http://developer.download.nvidia.com/compute/machine-learning/repos/'$release'/x86_64 /" > /etc/apt/sources.list.d/nvidia-machine-learning.list'`
`$ sudo apt update`

2. CUDA 설치

아래의 명령어로 cuda 10.0을 설치 할 수 있습니다.

`$ sudo apt-get install cuda-10-0`
그리고 아래의 명령어는 cuDNN 7.x을 설치하는 명령어 입니다.

`$ sudo apt-get install libcudnn7-dev`
CUDA와 cuDNN 라이브러리를 설치하면 텐서플로우를 설치할 준비가 완료된 것입니다.

3. 버전 확인

시스템에 설치된 CUDA 및 cuDNN 버전을 확인하기 위해서는 아래의 명령어를 실행하면 됩니다.
먼저 CUDA의 버전을 확인 하기 위해서는 아래의 명령어를 실행합니다.

`$ cat /usr/local/cuda/version.txt`
`CUDA Version 10.0.130`

그리고 시스템에 설치된 cuDNN의 버전을 확인 하기 위해서는 아래의 명령어를 사용합니다. cudnn.h 헤더 파일 없이 라이브러리 파일만 존재해도 실행에는 문제가 없습니다.

`$ cat /usr/include/cudnn.h | grep -E "CUDNN_MAJOR|CUDNN_MINOR|CUDNN_PATCHLEVEL"`
`#define CUDNN_MAJOR 7`
`#define CUDNN_MINOR 5`
`#define CUDNN_PATCHLEVEL 1`
`#define CUDNN_VERSION    (CUDNN_MAJOR * 1000 + CUDNN_MINOR * 100 + CUDNN_PATCHLEVEL)`

`$ sudo find / -name libcudnn*.*`
`/usr/lib/x86_64-linux-gnu/libcudnn.so.7`
`/usr/lib/x86_64-linux-gnu/libcudnn.so.7.5.1`
`/var/lib/dpkg/info/libcudnn7.list`
`/var/lib/dpkg/info/libcudnn7.md5sums`
`/var/lib/dpkg/info/libcudnn7.triggers`
`/var/lib/dpkg/info/libcudnn7.shlibs`