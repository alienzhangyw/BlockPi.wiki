本文介绍的是树莓派上使用BlockPi(v1.1.0+)控制[Sense HAT](https://www.raspberrypi.org/products/sense-hat/)扩展板的案例。

![](https://www.raspberrypi.org/homepage-9df4b/static/9b4bc8cbb37f886e1b68cf0122ff9474/a0db7/a222a1d657906db95efbca8b8467037fa1a89def_sense-hat-1733x1080-1-1733x1080.jpg)

如果你手头没有该扩展板，可以使用Raspbian上的Sense HAT Emulator软件进行仿真操作。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-14-40-43-emulator.png)



## 人行横道信号灯

效果见视频：

<https://video.zhihu.com/video/1221104755663024128>

首先初始化Sense HAT，勾选仿真可以使用Emulator软件。低亮度模式可以让LED点阵屏不那么刺眼。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-07-45-crossing_zh_1.png)

显示红灯的部分：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-09-45-crossing_zh_2.png)

显示绿灯的部分：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-10-12-crossing_zh_3.png)

显示绿灯倒计时：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-16-24-crossing_zh_4.png)

程序整体：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-16-56-crossing_zh_5.png)

代码存档文件在[这里](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/crossing%20signal%20light.xml)（右键另存为）。



## 指南针1

根据罗盘数据指示方向，效果见视频：

<https://video.zhihu.com/video/1221105094928134144>

罗盘0度（北方）为树莓派USB口的方向，故将点阵屏方向旋转90度。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-29-01-compass1_zh.png)

代码存档文件在[这里](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/compass1.xml)。



## 指南针2

更高级的模拟指~~南~~北针，指示北方。效果视频如下：

<https://www.zhihu.com/video/1221105403939074048>

首先在点阵屏上显示一个圆环，要点亮的像素点编号如图：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-40-13-circle.png)

将20个像素点依次保存在列表里：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-45-57-compass2_zh_1.png)

注意点阵屏左上角为[0, 0]，39号坐标为[7, 4]，用取模和整除运算获取对应坐标并点亮：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-47-42-compass2_zh_2.png)

获取北方对应的像素点编号并显示为红色。注意反转罗盘数据并将360度分为20份。红色移动后要将原位置变回蓝色。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-48-20-compass2_zh_3.png)

程序整体如图：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-52-20-compass2_zh_4.png)

代码存档文件在[这里](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/compass2.xml)。
