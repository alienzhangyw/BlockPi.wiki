There are usually two kinds of buzzer modules. One is active buzzer, which can be controlled as a digital output device. It has been mentioned [here](https://github.com/alienzhangyw/BlockPi/wiki/Sensors#infrared-alarm).

The other one is passive buzzer, which should be driven by a square wave in a certain frequency. ![Passive buzzer module](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/18-15-57-31-passive%20buzzer.png)

This page introduces how to use a **low-level trigger passive buzzer module** to play music.

<https://video.zhihu.com/video/1213141393801490432>

First of all, you need to find a sheet music, like the *"Twinkle Twinkle Little Star"* bellow.

!["Twinkle Twinkle Little Star"](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/18-15-59-25-little%20star.png)

Then you need to know the sound frequency of each note:

![Note Frequency Chart](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/18-16-00-42-Note-Frequency-Chart-Heroic-Audio.jpg)

With simple music theory, we can find that in the song *"Twinkle Twinkle Little Star"*, the frequency of note Do is 261.63Hz, Re is 293.66Hz, and so on.

In BlockPi, We use some variables to save the frequencies we need:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/18-17-17-22-buzzer_en_1.png)

Then save all the notes of the song to a list in order:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/18-17-17-32-buzzer_en_2.png)

*PS: I use this method to build the list because it looks good and it's convenient to modify. You can choose an easier one.*

Save the duration of each note to a list in the same way:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/18-17-17-45-buzzer_en_3.png)

Set the buzzer to a PWM output device. Change the frequency and the duration by traversing the list to play the notes:

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/18-17-17-51-buzzer_en_4.png)

*PS: Set the duty cycle to 0 and sleep for 0.1 seconds is aim to simulate the pauses between notes. You can use similar method to deal with the pause note in your music.*

The program is finished, just click Run to try it.

![](https://raw.githubusercontent.com/alienzhangyw/BlockPi/master/2020/02/18-17-18-02-buzzer_en_5.png)

The save file is [here](https://github.com/alienzhangyw/BlockPi/raw/master/tutorials/twinkle%20twinkle%20little%20star.xml)(Right-click and Save-as).