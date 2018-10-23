## How to install opencv
1.run this .sh to install

https://raw.githubusercontent.com/AastaNV/JEP/master/script/install_opencv3.4.0.sh

add -D BUILD_TIFF=ON in the CMAKE part

command line looks like this:

./install....sh /home/apps

2.follow these steps after intallation

https://www.jianshu.com/p/2408230ddbd7

3.if you use opencv to wake your NVcamera:

    VideoCapture capture("nvcamerasrc ! video/x-raw(memory:NVMM), width=(int)1280, height=(int)720,format=(string)I420, framerate=(fraction)24/1 ! nvvidconv flip-method=2 ! video/x-raw, format=(string)BGRx ! videoconvert ! video/x-raw, format=(string)BGR ! appsink");

    //capture.open(0);