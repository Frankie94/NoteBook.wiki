## 整体介绍
[1](https://www.cnblogs.com/lidabo/p/7359422.html),[2](https://www.cnblogs.com/lidabo/p/3974305.html)
## 加程序图标
1.//demo.rc 文件中`1 ICON "TEST.ico"`

2.编译成.o文件`windres demo.rc demo.o`

3.CMakeLists中添加`add_executable (helloDemo demo.cxx demo.o)`
## 加target_link_libraries
[自己建一个EXTRA_LIBS库](https://blog.csdn.net/hugewaves/article/details/10815929)
```
eg.CMakeLists.txt
cmake_minimum_required(VERSION 3.9)
project(serial)

set(CMAKE_CXX_STANDARD 11)

include_directories(
        ${catkin_INCLUDE_DIRS}
        include
        D:/libs/eigen
)

add_subdirectory(include)
set(EXTRA_LIBS ${EXTRA_LIBS} include)

add_executable(serial5 main.cpp include/res.o)

target_link_libraries(serial5
        ${EXTRA_LIBS}
        ${catkin_LIBRARIES}
)
```
