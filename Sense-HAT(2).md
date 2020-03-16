## Pong game

Run the classic Pong game on Sense HAT, here's the video:

<https://video.zhihu.com/video/1221850509822537728>

First of all, create a *draw_bat* function to draw the bat on the LED matrix, *bat_Y* is the middle of the bat.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/13-17-43-28-pingpong_en_1.png)

Use the joystick on Sense HAT to move the bat up and down. The main program keeps refreshing the bat's position:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/13-16-57-30-pingpong_en_2.png)

Create a *draw_ball* function to draw the ball, *posX* and *posY* are coordinates of the ball, and *Vx* and *Vy* are the velocities of the ball at two directions. When the ball touches the top or bottom edge, *Vy* reverses. When the ball touches the right edge or the bat, *Vx* reverses.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/13-17-43-37-pingpong_en_3.png)

If the ball gets to left edge, the game fails and shows “You lose!”, then restarts. Create an *initialize* function to initialize the variables.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/13-17-43-46-pingpong_en_4.png)

The main program with the ball added:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/13-17-43-53-pingpong_en_5.png)

The whole program:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/13-17-44-00-pingpong_en_6.png)

Try it yourself! You can add more features like points, levels...

The save file is [here](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/pong.xml)(right-click then save-as).
