Buttons are digital input devices. BlockPi support many different button to be used as input signal. I use button modules like these:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/03-18-30-45-button.jpg)

Connect the OUT pin to a GPIO port, VCC to 3.3V, GND to GND.

## Test input value

You'd better test and verify the input value with this code before using the botton(or any other input device):

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/03-20-25-06-Button_en_1.png)

The botton module I use returns 1 when not pressed, 0 when pressed.

## Button counter

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/03-20-25-26-Button_en_2.png)

The 'repeat until' part is jitters elimination, makes sure that one press one count.

## Button-trigger LED

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/03-20-26-01-Button_en_3.png)

## Single switch LED

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/03-20-26-10-Button_en_4.png)

## Switches between multiple LEDs

Use list to control multiple LEDs:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/03-20-26-22-Button_en_5.png)

It works like this: 

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/03-18-56-28-switch_between_leds.gif)
