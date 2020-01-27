# GPIO

关于树莓派的GPIO使用可以参考[这里](https://www.raspberrypi.org/documentation/usage/gpio/)。

BlockPi使用BCM编码对GPIO端口进行控制。

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-08-20-GPIO.png)



# LED

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-11-20-LED.png)

可以直接用杜邦线将LED小灯连接在GPIO端口，也可以使用面包板，或者其他扩展板。

我使用的是一款来自DFRobot的[IO扩展板](https://www.dfrobot.com.cn/goods-2041.html)。

![IO Expansion HAT for Raspberry Pi](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-35-58-IO%20Expansion%20HAT%20for%20Raspberry%20Pi.jpg)

将LED的正极连接在一个GPIO端口，负极接GND。

## 闪烁的LED

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-22-46-LED_zh_1.png)

或者

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-23-19-LED_zh_2.png)

或者

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-25-42-LED_zh_3.png)

## 呼吸灯

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-26-58-LED_zh_4.png)

## 红绿灯

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-27-34-LED_zh_5.png)

也可以使用RGB LED模块来实现![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-28-48-RGB%20LED.png)

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/01/27-16-29-34-LED_zh_6.png)
