开发环境:<br>
    Win10 <br>
    Qt 5.9.0(Qt Creator 4.3.1)

编译:<br>
    Desktop Qt 5.9.0 MinGW 32bit

运行:<br>
    需要将依赖文件拷贝到可执行目录,以debug为例：<br>
1.     1.通过windeployqt命令拷贝QT的依赖项。<br>
1.     2.通过output\win32\copydepends_debug.bat拷贝ffmpeg和opencv的依赖项:<br>
      AudioVideoTest\third\ffmpeg\20200424-a501947-win32-shared\bin、 <br>
      AudioVideoTest\third\opencv_420\mingw_32bit_debug\install\x64\mingw\bin。<br>
      当然也可以通过添加环境变量或其它更好的方式来实现，欢迎交流。