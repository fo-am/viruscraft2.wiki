# How to set up the robot virus

Parts
* 10 robotic triangles (with cables)
* 10 blank triangles
* Base and 'core'
* Raspberry Pi Zero
* Extra circuit board for Raspberry Pi
* Raspberry Pi connector cable
* 6V Power brick
* 5V Raspberry Pi Power supply
* 4 sensor boxes
* Something with a screen which has wifi (laptop, tablet, TV...)

## Basic setup

![](https://raw.githubusercontent.com/fo-am/viruscraft2/main/docs/schematic1.png)

## Turning on

1. Plug in power brick 
2. Plug in pi power
3. Wait a few seconds
4. Log in to 'viruscraft' (password is 'viruscraft') on wifi on the device you want to use as a screen
5. Go to [http://viruscraft.wlan](http://viruscraft.wlan) - the game should load. 

## Turning off procedure

You can just unplug everything, but doing that means there is a very small chance the sdcard on the Pi will get corrupted - so we have added a shutdown button hidden in the game.

1. Click in the top left of the intro screen.
2. This gives you access to the "secret page" - click on shut down pi
3. Wait for the green LED on the Pi to flash ten times - when it goes out it's safe to unplug everything

## Troubleshooting

### Sensor box flashing

This happens when it can't read the sensor properly, unplug and re-plug in the box and it should pick it up again.

## Logging in to the Pi

It's possible to log into the Pi over ssh, handy to debug things with more detail.

1. Connect to the viruscraft wifi as above
2. Type `ssh pi@viruscraft.wlan` in a terminal
3. Password is 'robotcapsid'
4. One example thing you can check is if all triangles and sensors are connected correctly to the Pi with `i2cdetect -y 1`

...



