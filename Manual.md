# How to set up the robot virus

## Parts

* 10 robotic triangles (with cables)
* 2 backup robot triangles
* 10 blank triangles
* Base and 'core'
* Raspberry Pi Zero (with sdcard plugged in)
* Extra circuit board for Raspberry Pi
* Spare Pi Zero, sdcard and circuit board
* Raspberry Pi connector cable
* 6V Power brick
* 5V Raspberry Pi Power supply
* 4 sensor boxes
* Something with a screen which has wifi (laptop, tablet, TV...)

## Basic setup

Once the virus is built and working, all you should need to do is plug both the power supplies in and connect the sensors. This manual describes the full setup for completeness. 

![](https://raw.githubusercontent.com/fo-am/viruscraft2/main/docs/schematic1.png)

## Wiring diagram including the capsid triangles

The plugs and sockets only work in one direction (the colours on the cables should match) where they plug into a circuit board it's possible to get them the wrong way around, so this is explained in the diagram. Nothing will go wrong if they are plugged in the wrong way around, it just won't work until it's fixed.

![](https://raw.githubusercontent.com/fo-am/viruscraft2/main/docs/capsid-schematic.png)

The 10 triangles are split into two groups that connect via the two plugs - this helps with the voltages, but isn't absolutely required - e.g. if one side has 6 and the other 4 it should still work fine. 

The system is designed to distribute the current 5 shapes on the game virus across the 10 robot triangles. It should work with one or two not operational, but won't be able to show the virus properly with less than 5 triangles working. It should also work with more than 10.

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

### Sensor box flashing continuously

This happens when it can't read the sensor properly, unplug and re-plug in the box and it should pick it up again. If not, check under the lid and make sure the cable is plugged into the sensor properly which is mounted in the lid.

### Sensor box flashes intermittently, or doesn't activate at all

This can happen if there is dust on the clear acrylic window in the box lid, try clearing it. Some false positives will still happen due to reflections or lighting conditions occasionally. 

### No triangles move on the virus (or half don't)

Do the sensors still flash when you move your hands over them?
* Yes: This indicates a problem between the Pi and the virus
   - Check the cable where it connects to two first triangles
   - Switch the main cable for a spare
* No: This indicates a problem with the power
   - Check the 6V power connection is plugged in.
   - Check the cable where it connects to the Pi

### Shapes in one triangle don't move at all

If one triangle is not responding/never moves: 

1. Check the connector to the printed circuit board 
2. Try replacing the cable with a spare

### The sensors detect hand hovering, but are not read by the game

This indicates a problem with the serial communication:

1. Check the internet is still connected on the screen device.
1. Reboot the Pi.
2. Check that none of the connectors for the triangle circuit boards are the wrong way around.

### Shapes in robot triangle jam

If the shapes are getting stuck in one of the triangles, you may need to bend the wire linkage to free more space around the wooden dowels that move up and down. Also the mechanism has been oiled, but this may need to be done again after some time.

## Logging in to the Pi

It's possible to log into the Pi over ssh, handy to debug things with more detail.

1. Connect to the viruscraft wifi as above
2. Type `ssh pi@viruscraft.wlan` in a terminal
3. Password is 'robotcapsid'
4. One example thing you can check is if all triangles and sensors are connected correctly to the Pi with `i2cdetect -y 1`

...



