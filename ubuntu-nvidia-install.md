## https://askubuntu.com/questions/1292120/is-there-a-ppa-for-having-nvidia-cuda-toolkit-with-the-latest-cuda-11-1-for-ub  

1. Open the terminal and remove any NVIDIA traces that you may have on your system.

   ```none
   sudo rm /etc/apt/sources.list.d/cuda*
   sudo apt remove --autoremove nvidia-cuda-toolkit
   sudo apt remove --autoremove nvidia-*
   ```

2. Setup the correct CUDA PPA on your system.

   ```none
   export DISTRO=ubuntu2004
   export ARCHITECTURE=x86_64
   sudo apt update
   sudo add-apt-repository ppa:graphics-drivers
   sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/${DISTRO}/${ARCHITECTURE}/7fa2af80.pub 
   sudo bash -c "echo deb\ http://developer.download.nvidia.com/compute/cuda/repos/${DISTRO}/${ARCHITECTURE}/\ / > /etc/apt/sources.list.d/cuda.list"  
   sudo bash -c "echo deb\ http://developer.download.nvidia.com/compute/machine-learning/repos/${DISTRO}/${ARCHITECTURE}\ / > /etc/apt/sources.list.d/cuda_learn.list"  
   ```

3. Install CUDA 11.1 packages.

   ```none
   sudo apt update
   sudo apt -y install cuda-11-1
   sudo apt install libcudnn8
   ```

4. Specify the PATH to CUDA in the '.profile' file. Open the file by running `sudo nano ~/.profile` and add the following lines at the end of the file:

   ```none
   # set PATH for cuda 11.1 installation
   if [ -d "/usr/local/cuda-11.1/bin/" ]; then
       export PATH=/usr/local/cuda-11.1/bin${PATH:+:${PATH}}
       export LD_LIBRARY_PATH=/usr/local/cuda-11.1/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
   fi
   ```

   Use the keyboard combination Ctrl + O and after that press Enter to save the file to its current location. Use the keyboard combination Ctrl + X to exit nano.

5. Restart with `sudo reboot` and check the versions of the installation.

   CUDA:

   ```none
   nvcc  --version
   ```

   NVIDIA driver:

   ```none
   nvidia-smi
   ```

   libcudnn:

   ```none
   /sbin/ldconfig -N -v $(sed ‘s/:/ /’ <<< $LD_LIBRARY_PATH) 2>/dev/null | grep libcudnn
   ```