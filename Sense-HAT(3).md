## SNAKE game

This page introduces the classic Snake game on Sense HAT.

#### Draw snake

Use a list to save the coordinates of the snake's head, and a 2D list to save all the pixels of the body. The head is green and the body is blue.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-15-42-21-snake_en_1.png)

It works like this:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-14-17-05-snake1.jpg)

#### Move the snake

Use a *direction* variable to save the direction the the snake moves to. *next* means the pixel that the head is moving to. When the head goes right, X coordinate increases by 1 (back to 0 if larger than 7) and Y stays the same. Former head pixel becomes the first of the body, and the new head is *next*. Then remove the last pixel of the body. Repeat drawing and moving and the snake will be moving on the LED matrix.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-15-42-30-snake_en_2.png)

It works like this:

<https://www.zhihu.com/video/1222903128753917952>

#### Use joystick

Complete the code of other three direction in the *move* function, then add joystick control in the main program to change the *direction*.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-15-42-41-snake_en_3.png)

It works like this:

<https://www.zhihu.com/video/1222903425219928064>

#### Draw apples

Create a *draw_apple* function to draw a red apple in random space. Be advised that the apple should not be drawn on the snake's head or body. The apple will refresh when the snake eats it.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-15-42-54-snake_en_4.png)

#### Eat and grow

Use a *score* variable to record the apples be eaten. Modify the *move* function, increase *score* by 1 when the snake eats an apple. The body increases by 1 pixel every 5 apples be eaten, the last pixel will be kept, otherwise it will be removed.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-15-43-06-snake_en_5.png)

It works like this:

<https://www.zhihu.com/video/1222903602823741440>

#### Speed up

The shorter time in the sleep block in the main loop, the faster the snake moves. Turn the *pause* time into a variable. It becomes shorter every 25 apples be eaten.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-15-43-17-snake_en_6.png)

#### Game over

Use a *dead* flag. When you'er playing normally the *dead* is False; in *move* function, if the head bites her own body, you lose the game and *dead* changes to True. After that, show a message and your score, initialize all the variables and start the game again.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-15-43-27-snake_en_7.png)

It works like this:

<https://www.zhihu.com/video/1222903845682139136>

#### Full program

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/03/16-15-44-03-snake_en_8.png)

The program save file is [here](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/snake.xml)(right-click then save-as).
