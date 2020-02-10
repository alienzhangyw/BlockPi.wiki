![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/10-20-40-03-sensors.jpg)

## Infrared alarm

BlockPi support many different kinds of **single output digital sensors**.

For example, a **infrared trace sensor** like this![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/10-19-43-15-infrared.jpg)

can make an infrared alarm with a **high-level trigger active buzzer**:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/10-21-06-07-sensors_en_1.png)

*PS: The IR sensor in this tutorial outputs 0 when it's blocked.*

## Passageway induction lamp

We can simulate a passageway induction lamp by using a **light sensor**, a **sound sensor** and a LED.

The lamp won't light up in the day when it's bright, but will light up for a few seconds when there is loud noise at dark night.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/10-21-06-32-sensors_en_2.png)

See the video below:

<https://video.zhihu.com/video/1210300305264504832>

*PS: The sound sensor in this tutorial outputs 0 when there is loud sound, the light sensor outputs 0 when it's bright.*

## Backing-up indicator lamp

BlockPi also support **HC-SR04 ultrasonic distance sensor**. For example, you can use it to simulate a backing-up indicator lamp in a vehicle with a RGB LED.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/10-21-06-45-sensors_en_3.png)

See the video below:

<https://video.zhihu.com/video/1210300741636005888>
