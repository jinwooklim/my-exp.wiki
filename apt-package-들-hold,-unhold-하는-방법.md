sudo apt upgrade를 하면 전부 업그레이드가 됨.

따라서, except 할 패키지를 설정하려고 한다.

* Hold
`sudo apt-mark hold package_name`

* Show all Holds
`sudo apt-mark showhold`

* Unhold
`sudo apt-mark unhold package_name`