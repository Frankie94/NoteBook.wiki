# 相机
## 1.奥比中光RGBD
如何驱动：https://www.ncnynl.com/archives/201703/1444.html
如何标定：未成功
## 2.小觅双目
如何开始：https://slightech.github.io/MYNT-EYE-SDK/getting_started_linux.html

如何标定：`$ cd $MYNTEYE_SDK_ROOT`

            `$ ./tools/stereo_calib -w=9 -h=6 -s=25 -n=12 -i=1`

更多标定信息参考：https://slightech.github.io/MYNT-EYE-SDK/calibrate_with_opencv.html