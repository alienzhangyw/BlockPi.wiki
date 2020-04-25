# GPIO

关于树莓派的GPIO使用可以参考[这里](https://www.raspberrypi.org/documentation/usage/gpio/)。

BlockPi使用BCM编码对GPIO端口进行控制。

![](images/GPIO.png)



# LED灯

![](images/LED.png)

可以直接用杜邦线将LED小灯连接在GPIO端口，也可以使用面包板，或者其他扩展板。

我使用的是一款来自DFRobot的[IO扩展板](https://www.dfrobot.com.cn/goods-2041.html)。

![IO Expansion HAT for Raspberry Pi](images/IO%20Expansion%20HAT%20for%20Raspberry%20Pi.jpg)

将LED的正极连接在一个GPIO端口，负极接GND。

## 闪烁的小灯

![](images/LED_zh_1.png)

或者

![](images/LED_zh_2.png)

或者

![](images/LED_zh_3.png)

## 呼吸灯

![](images/LED_zh_4.png)

## 红绿灯

![](images/LED_zh_5.png)

也可以使用RGB LED模块来实现![](images/RGB%20LED.png)

![](images/LED_zh_6.png)
