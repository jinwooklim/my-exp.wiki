작성일 : 2021.03.03  
Version : chrome-remote-desktop/stable,now 89.0.4389.45 amd64  
--  

1. /opt/google/chrome-remote-desktop/chrome-remote-desktop --stop

2. sudo cp /opt/google/chrome-remote-desktop/chrome-remote-desktop /opt/google/chrome-remote-desktop/chrome-remote-desktop.orig

3. sudo gedit /opt/google/chrome-remote-desktop/chrome-remote-desktop

4. 
```
DEFAULT_SIZES="1920x1080"
...

FIRST_X_DISPLAY_NUMBER = 0 
# or FIRST_X_DISPLAY_NUMBER = 1
...

#while os.path.exists(X_LOCK_FILE_TEMPLATE % display):
#  display += 1
...

  def launch_session(self, x_args):
    self._init_child_env()
    self._setup_pulseaudio()
    self._setup_gnubby()
    #self._launch_x_server(x_args)
    #if not self._launch_pre_session():
    #  # If there was no pre-session script, launch the session immediately.
    #  #self.launch_x_session()
    display=self.get_unused_display_number()
    self.child_env["DISPLAY"]=":%d" % display
...

5. /opt/google/chrome-remote-desktop/chrome-remote-desktop --start