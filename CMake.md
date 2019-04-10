## 整体介绍
[1](https://www.cnblogs.com/lidabo/p/7359422.html)[2](https://www.cnblogs.com/lidabo/p/3974305.html)
## 加程序图标
1.//demo.rc 文件中`1 ICON "TEST.ico"`

2.编译成.o文件`windres demo.rc demo.o`

3.CMakeLists中添加`add_executable (helloDemo demo.cxx demo.o)`