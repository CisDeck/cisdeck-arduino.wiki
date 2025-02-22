# How to build your own Cisdeck Hardware

## Introduction

To be able to use our Cisdeck Software, you need Cisdeck Hardware. You can build it yourself as we're not selling any ourselves.
It's really simple and the only thing you'll need are some parts and basic Arduino Knowledge.

## Parts you need
- Arduino Nano (You can do it with a different arduino, but you'll probably need a different arduino software for it)
- 4x4 Matrix Membrane Keypad (A very cheap keypad you'll basically find everywhere on the internet)
- A Mini USB Cable (probably supplied in the package of the arduino)
- Some cardboard or a 3d printed case (optional, feel free to post a picture of your own cisdeck case. We're interested in seeing custom built ones)

## Tutorial
1. The first part is very simple.
Connect the following keypad pins to the arduino pins:
From left to right (on the keypad) to the following arduino pins:
```1 - D5
2 - D6
3 - D7
4 - D8
5 - D9
6 - D10
7 - D11
8 - D12
```

It should look like this:
![image](https://github.com/user-attachments/assets/914b5769-c4be-437a-b51e-cafa6a0c05f6)
![image](https://github.com/user-attachments/assets/a857e352-1a23-4f9d-a6e3-10cd87840fac)


2. Next you'll need to download Arduino IDE on your computer and open the [Cisdeck Arduino File](https://github.com/CisDeck/cisdeck-arduino/blob/main/Cisdeck.ino).
**Now install the Keypad library. Go to Sketch > Include Library > Manage Libraries and search for “keypad”. Click on the library, then click install.**

2,5. Download FTDI Drivers using this tutorial:
https://support.arduino.cc/hc/en-us/articles/4411305694610-Install-or-update-FTDI-drivers

3. After connecting the arduino nano to the PC/Laptop using a Mini USB Cable, you need to specify the arduino type on Tools -> Board -> Arduino AVR Boards -> Arduino Nano and the Port on Tools -> Port. (This is the USB Port where the Arduino is connected)
**Important: If the port section is greyed out, you'll probably need to restart arduino ide or your computer (because of the FTDI drivers)**
![image](https://github.com/user-attachments/assets/706b7b5d-4036-4198-bb63-dcae49e13328)


4. Now you simply need to click "Upload" on the top left to upload this code to the arduino. **If it doesn't work**: Click on Tools again -> Processor and try with a different processor option.

5. Download the [Cisdeck Software](https://github.com/CisDeck/cisdeck-software) at the right under "Releases", install it, start it and it should automatically find your new Cisdeck Hardware!

6. Now you're done with the technical part. Decorate your newly built Cisdeck with a custom case and let your creativity run wild.

**Feel free to send us images of your custom-built Cisdeck! We'll appreciate your effort to contribute to the community of Cisdeck.**

**If you have questions or problems during this tutorial, feel free to create an Issue in Github or directly message an administrator of the Cisdeck Repository.**