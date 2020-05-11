ubuntu 18.04를 macOS Mojave 처럼 만들어보기.



1. 사전준비

   1. ```shell
      sudo apt-get install gtk2-engines-murrine gtk2-engines-pixbuf gnome-tweaks
      ```

   2. Ubuntu Software에서 **user themes gnome shell extension** 다운로드

      

2. 다운로드

   1. McMojave GNOME-LOOK.org : https://www.gnome-look.org/p/1275087/

      이 테마의 github 주소 : https://github.com/vinceliuice/Mojave-gtk-theme
      GNOME-LOOK.org에서 File , Mojave-light를 다운 받는다.

   2. McMojave의 아이콘 github 주소 : https://github.com/vinceliuice/McMojave-circle

      

3. 설치

   1. `tar xzvf Mojave-*.xz`

   2. `cd Mojave~`

      1. `cp -r ~/.themes`

   3. `cd McMoojave-circle Icon`

      1. `./install.sh -a`

         

4. 적용

   1. Tweaks에 간다.

   2. Apperance (Themes)

      1. Application : Mojave-light~~

      2. Icons : McMojave-circle~~

      3. Shell : Mojave-light-~~

         

5. Dock 위치 옮기기

   1. To move left dock to bottom:

      1. ```shell
         gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
         ```

   2. To shorten the dock:

      1. ```shell
         gsettings set org.gnome.shell.extensions.dash-to-dock extend-height false
         ```

