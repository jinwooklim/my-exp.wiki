참조  
http://solarisailab.com/archives/2627  
https://github.com/horovod/horovod  
https://samishappy.tistory.com/25  
http://lsi.ugr.es/jmantas/pdp/ayuda/datos/instalaciones/Install_OpenMPI_en.pdf  

### 설치
1. `https://www.open-mpi.org/software/ompi/v4.0/`   
2. Download and Extract 'openmpi-4.0.2.tar.gz'  
3. `cd ./openmpi-4.0.2.tar.gz`
4. `./configure --prefix=/usr/local`  
It is necessary to add on the prefix the installation directory we want to use for OpenMPI.  
The normal thing to do would be to select the next directory “/home/'user'/.openmpi”.  
5. `make all install`

### 설치완료 확인
1. `$ mpirun`