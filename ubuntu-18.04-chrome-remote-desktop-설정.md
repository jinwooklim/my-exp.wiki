출처 : https://blog.naver.com/hdh7485/221444142342

1. `sudo usermod -a -G chrome-remote-desktop 계정이름`

2. `/opt/google/chrome-remote-desktop/chrome-remote-desktop --stop`

3. `sudo cp /opt/google/chrome-remote-desktop/chrome-remote-desktop /opt/google/chrome-remote-desktop/chrome-remote-desktop.orig`

4. `sudo gedit /opt/google/chrome-remote-desktop/chrome-remote-desktop`
5. `FIRST_X_DISPLAY_NUMBER = 0`
6. ```{.python}
      #while os.path.exists(X_LOCK_FILE_TEMPLATE % display):
      #  display += 1
   ```
7. ```{.python}
    def launch_session(self, x_args):
      self._init_child_env()
      self._setup_pulseaudio()
      self._setup_gnubby()
      #self._launch_x_server(x_args)
      #self._launch_x_session()
      display = self.get_unused_display_number()
      self.child_env["DISPLAY"] = ":%d" % display
   ```
8. _launch_x_server() 와  _launch_x_session() 을 주석처리

9. `/opt/google/chrome-remote-desktop/chrome-remote-desktop --start`