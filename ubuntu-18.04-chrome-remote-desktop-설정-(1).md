# * Automatic
https://gist.github.com/tonylambiris/d9b37f224b166a823eb8115911114019  
페이지 (2)로 이동  
[https://github.com/jinwooklim/my-exp/wiki/ubuntu-18.04-chrome-remote-desktop-%EC%84%A4%EC%A0%95-(2)](https://github.com/jinwooklim/my-exp/wiki/ubuntu-18.04-chrome-remote-desktop-%EC%84%A4%EC%A0%95-(2))

# * Manual
출처 : https://blog.naver.com/hdh7485/221444142342  

## Install
1. `sudo apt install chrome-remote-desktop`  
   or  
2. `wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb`  
   `sudo dpkg -i ~/Downloads/chrome-remote-desktop_current_amd64.deb`  

## Add remote group
3. `sudo usermod -a -G chrome-remote-desktop $USER`  
4. `sudo reboot`  

## Revision chrome-remote-desktop code
5. `/opt/google/chrome-remote-desktop/chrome-remote-desktop --stop`  

6. `sudo cp /opt/google/chrome-remote-desktop/chrome-remote-desktop /opt/google/chrome-remote-desktop/chrome-remote-desktop.orig`  

7. `sudo gedit /opt/google/chrome-remote-desktop/chrome-remote-desktop`  
8. `FIRST_X_DISPLAY_NUMBER = 0`  
9. ```{.python}
      #while os.path.exists(X_LOCK_FILE_TEMPLATE % display):
      #  display += 1
   ```
10. ```{.python}
    def launch_session(self, x_args):
      self._init_child_env()
      self._setup_pulseaudio()
      self._setup_gnubby()
      #self._launch_x_server(x_args)
      #self._launch_x_session()
      display = self.get_unused_display_number()
      self.child_env["DISPLAY"] = ":%d" % display
    ```
11. _launch_x_server() 와  _launch_x_session() 을 주석처리  

## Restart  
12. `/opt/google/chrome-remote-desktop/chrome-remote-desktop --start  `