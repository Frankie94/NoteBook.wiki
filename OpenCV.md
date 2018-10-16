# 安装(很全面)
https://blog.csdn.net/cocoaqin/article/details/78163171

还解决了.so的问题

# python调用opencv需要：
$pip install py-opencv

$pip install opencv-python

# 问题解决
## 编译提示“未定义的引用”
g++ first.cpp -o first `pkg-config --libs --cflags opencv` -ldl

或在CMAKE中加入：

find_package( OpenCV REQUIRED )

add_executable(markerDetect detector.cpp)

target_link_libraries(markerDetect ${OpenCV_LIBS} )
