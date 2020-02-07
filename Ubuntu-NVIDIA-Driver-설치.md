Reference : https://hiseon.me/linux/ubuntu/install_nvidia_driver/




1. `$ release="ubuntu"$(lsb_release -sr | sed -e "s/\.//g")`
1. `$ echo $release`

1. `$ sudo apt install sudo gnupg`
1. `$ sudo apt-key adv --fetch-keys "http://developer.download.nvidia.com/compute/cuda/repos/"$release"/x86_64/7fa2af80.pub"`
1. `$ sudo sh -c 'echo "deb http://developer.download.nvidia.com/compute/cuda/repos/'$release'/x86_64 /" > /etc/apt/sources.list.d/nvidia-cuda.list'`
1. `$ sudo sh -c 'echo "deb http://developer.download.nvidia.com/compute/machine-learning/repos/'$release'/x86_64 /" > /etc/apt/sources.list.d/nvidia-machine-learning.list'`
1. `$ sudo apt update`

1. `$ sudo apt-get install nvidia-driver-410`
1. `$ sudo apt-get install dkms nvidia-modprobe`

1. `$ nvidia-smi`