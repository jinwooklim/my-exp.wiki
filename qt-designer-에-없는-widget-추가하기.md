Ref : https://stackoverflow.com/questions/47259825/how-to-insert-video-in-ui-file-which-made-at-qt-designer  
--
Qt Designer does not show all the Qt widget, and often we want to add our own widget through Qt, for that there are at least 2 solutions, the first is to create a plugin and load it to Qt Designer, and the other is simpler. promote the widget, the latter is what I will show in this answer.

For this you must make certain minimum changes, I do not know what type of widget is the one you use in the blue box but you must change it to the Widget type that is in the sub-menu of the containers as shown in the following image:

after them you must right click on the widget and select **Promote to ...**, then a dialogue will appear, in the part of Promoted class name you must place **QVideoWidget**, and in the part of Header File you must place **PyQt5.QtMultimediaWidgets**, then press the add button and then Promote: