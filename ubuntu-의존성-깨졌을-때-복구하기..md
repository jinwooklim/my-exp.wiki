1. `sudo apt --fix-broken install  `

2. 안될경우  
* `dpkg: error processing archive /var/cache/apt/archives/libcublas-dev ...`를 참고하여  
* `sudo dpkg -i --force-overwirte /var/cache/apt/archives/libcublas-dev ...`를 수행한다.  
* `sudo apt --fix-broken install`를 다시 수행.  
* `sudo apt update && sudo apt upgrade` 수행.  