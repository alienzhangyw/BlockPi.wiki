Buttons are digital input devices. BlockPi support many different button to be used as input signal. I use button modules like these:

![](images/button.jpg)

Connect the OUT pin to a GPIO port, VCC to 3.3V, GND to GND.

## Test input value

You'd better test and verify the input value with this code before using the botton(or any other input device):

![](images/button_en_1.png)

The botton module I use returns 1 when not pressed, 0 when pressed.

## Button counter

![](images/button_en_2.png)

The 'repeat until' part is jitters elimination, makes sure that one press one count.

## Button-trigger LED

![](images/button_en_3.png)

## Single switch LED

![](images/button_en_4.png)

## Switches between multiple LEDs

Use list to control multiple LEDs:

![](images/button_en_5.png)

It works like this: 

![](images/switch_between_leds.gif)
