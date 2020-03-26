## 重力钢珠迷宫

本文介绍在Sense HAT上利用重力感应玩钢珠迷宫游戏的教程。BlockPi软件需要更新到v1.1.1以上版本。

演示视频如下：

<https://video.zhihu.com/video/1226591380837199872>

首先初始化Sense HAT，需要启用陀螺仪和加速度计。设计几个迷宫保存在列表里，红色代表墙，绿色代表目标出口。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/26-18-54-25-marble_zh_1.png)

建立游戏初始化的函数，随机选择一个迷宫，并且初始化钢珠的位置变量。*x*、*y*代表钢珠当前坐标，*new_x*和*new_y*代表将要移动到的位置。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/26-18-56-49-marble_zh_2.png)

接着编写主程序：先调用初始化函数，然后是主循环。钢珠在*maze*迷宫里的位置是第*8y+x+1*个像素。每次钢珠移动时，先将原像素变黑，然后调用*move_marble*函数移动钢珠，将新位置变成白色，刷新整个迷宫的显示。如果钢珠移动到了绿色的目标位置，则游戏结束，显示胜利消息，然后按下摇杆重新开始。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/26-18-57-24-marble_zh_3.png)

最关键的是*move_marble*函数的编写。Sense HAT上获取的运动方向数据是以飞行器的轴系记录的字典，包含roll、pitch、yaw三个轴转动的角度。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/26-19-14-35-orientation.png)

根据*pitch*和*roll*旋转的角度选择钢珠的移动的方向：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/26-19-15-50-marble_zh_4.png)

对红色的墙壁进行检测，只有当新位置不是红色才能移动：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/26-19-18-45-marble_zh_5.png)

完整的*move_marble*函数如图：

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/26-19-19-11-marble_zh_6.png)

程序全部编写完毕，完整的存档文件[在此](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/marble%20maze.xml)（右键另存为）。
