This page introduces some tutorials of BlockPi(v1.1.0+) controlling the [Sense HAT](https://www.raspberrypi.org/products/sense-hat/) expansion board.

![](https://www.raspberrypi.org/homepage-9df4b/static/9b4bc8cbb37f886e1b68cf0122ff9474/a0db7/a222a1d657906db95efbca8b8467037fa1a89def_sense-hat-1733x1080-1-1733x1080.jpg)

If you don't have a physical Sense HAT, you can use the Sense HAT Emulator on your Raspbian to emulate it.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-14-40-43-emulator.png)

## Crossing signal light

See the video bellow:

<https://video.zhihu.com/video/1221104755663024128>

First of all, initialize the Sense HAT, tick Emulator if you're using it. Low lightness mode is useful in dark environment.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-58-51-crossing_en_1.png)

To display the red light symbol:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-58-58-crossing_en_2.png)

To display the green light symbol:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-59-07-crossing_en_3.png)

To display the green reversed counter:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-59-18-crossing_en_4.png)

The whole program:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-59-25-crossing_en_5.png)

The save file is [here](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/crossing%20signal%20light.xml)(Right-click then save-as).

## Compass 1

Displays direction letter like a compass, see the video bellow:

<https://video.zhihu.com/video/1221105094928134144>

0 degree(North) of the compass is the direction of the USB ports on the RPi board, so you have to turn the LED Matrix 90 degrees clockwise.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-53-55-compass1_en.png)

The save file is [here](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/compass1.xml).

## Compass 2

A more premium compass, indicates North. Video bellow:

<https://www.zhihu.com/video/1221105403939074048>

First, display a circle on the LED Matrix. These are the indexes to the pixels you need:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-15-40-13-circle.png)

Save the 20 pixels in a list in turn:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-54-10-compass2_en_1.png)

Be advised that the X-Y coordinate of the left-top of the Matrix is [0, 0], and pixel No.39 is [7, 4]. Use modulo and exact division to get the coordinates and light the pixels.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-54-16-compass2_en_2.png)

Get the index of North direction and turn the pixel red. You should reverse the compass data and divide it to 20 parts. When the red pixel moves, don't forget to turn the previous one blue.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-54-29-compass2_en_3.png)

The whole program:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/11-16-54-39-compass2_en_4.png)

The save file is [here](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/compass2.xml).
