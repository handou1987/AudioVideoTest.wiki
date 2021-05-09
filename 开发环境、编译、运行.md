开发环境:
    Win10 
    Qt 5.9.0(Qt Creator 4.3.1)

编译:
    Desktop Qt 5.9.0 MinGW 32bit

运行:
    需要将依赖文件拷贝到可执行目录,以debug为例：

    1.通过windeployqt命令拷贝QT的依赖项。
    2.通过output\win32\copydepends_debug.bat拷贝ffmpeg和opencv的依赖项(AudioVideoTest\third\ffmpeg\20200424-a501947-win32-shared\bin、 
      AudioVideoTest\third\opencv_420\mingw_32bit_debug\install\x64\mingw\bin )。
    当然也可以通过添加环境变量或其它更好的方式来实现，欢迎交流。