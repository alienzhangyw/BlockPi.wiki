BlockPi v1.1.4 added support for Raspberry Pi Camera Module.

## Connect and enable the Camera Module

Ensure your Raspberry Pi is turned off, plug in the Camera Module as follows:

![](images/connect-camera.gif)

It looks like this when connected:

![](images/pi-camera-attached.jpg)

*PS: There are different versions of Pi Camera Modules.* 

Turn on your Raspberry Pi and find the Raspberry Pi configuration in the main menu.

![](images/pi-configuration-menu.png)

Enables the camera in the Interfaces tab then click OK.

![](images/pi-configuration-interfaces-annotated.png)

## Take a picture

Use the blocks in PiCamera category to build a simple program:

![](images/camera_en_1.png)

The preview window can only be displayed on HDMI displays. Sleep for 2 seconds is recommended to warm up the camera. The picture is saved in the Desktop folder by default, you can change the path by modifying the file name.

Sample picture:

![](images/camera_image.jpg)

You can use different sensors to decide when to take a picture, and you can use the professional blocks to change the camera's setting.

## Take pictures in a row

Use a loop to take pictures in a row and name them with numbers:

![](images/camera_en_2.png)

## Add annotation

You can add an annotation to the picture on the top, with selected text size and color.

![](images/camera_en_3.png)

It works like this:

![](images/camera_annotation.jpg)

## Image Effects

You can change the image effects of the camera:

![](images/camera_en_4.png)

For example, sketch effect:

![](images/camera_sketch.jpg)

or oil paint effect:

![](images/camera_oilpaint.jpg)

## Record a video

The camera can record videos in H264 format:

![](images/camera_en_5.png)

*PS: Some image effects are also available in videos.*

You can open the video files with a video player like VLC or PotPlayer, on your Raspberry Pi or Windows PC.

## HTTP web stream

Start web streaming easily:

![](images/camera_en_6.png)

The url of the stream is http://your-rpi-ip:port/stream.mjpg, you can open it with any web browser, or video player like PotPlayer which support web streams.

![](images/camera_streaming.png)

*PS: Higher resolution and framerate means higher bandwidth usage, so choose them wisely.*

## About autorun on boot

It's easy to do if you want to run your code build in BlockPi on boot. When you have build your code blocks in BlockPi, just run it once and there will be a code.py file in your Desktop folder. Open the file browser, locate to /etc folder and find the rc.local. Open it with a text editor, add "sudo python3 code.py's path" before "exit 0", for example:

```bash
sudo python3 /home/pi/Desktop/code.py
```

![](images/autorun.png)

Save the file and reboot your Raspberry Pi.
