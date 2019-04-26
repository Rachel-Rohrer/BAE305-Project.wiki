# Magic 8 - Box

## By: Abby Olaleye, Gracie Miller, and Rachel Rohrer
# Summary

***Is the summary of appropriate length? Does it describe the project and results? Clearly and concisely describes the project and results.***

The goal of this project was to build a Magic-8 Ball. The features it was supposed to have were to be controlled by an Arduino, detect when a user was shaking it, clearly display a random response when shaken, have a switch to turn the device on, and be protected by a visually pleasing outer case. Difficulties were mainly in merging various parts of code, as it was written in sections and combined later. The result is a gadget similar to that of a Magic-8 ball. Our project is a battery powered Magic-8 *Box* that runs on an Arduino. The Magic-8 box works similarly to a Magic-8 ball. It provides a message on an LED screen rather than on a die after being shook. Before the LED screen will display a message, the battery pack first needs to be attached to provide power to the device and the button needs to be pushed in order to turn the screen on.

***should be > 125 words***

***is 160 right now***

# Materials
* Arduino Board
* Breadboard
* Connecting wires
* Battery pack including 4 AA batteries
* Diymore 6DOF MPU 6050 accelerometer
* Adafruit 1.44" Color TFT LCD Display with MicroSD Card breakout - ST7735R
* Push button 
* 3-D printer and compatible design software

# Assembly Procedures

Using a design software (e.g Autodesk Inventor or Fusion) design a 3-D model of the box. The box can be printed at once without the top (which should be detachable) or in parts. Printing in parts is suggested because in a case of failure re-printing one part is smarter than re-printing the whole box. 

Using a 3-D printer print the box that is intended to act as a visually appealing case to hold  all of the components of this project. Pictures of the design of the box can be seen below

![](https://raw.githubusercontent.com/Rachel-Rohrer/BAE305-Project/master/Assembly%20of%20Magic%20Box%20parts.JPG)
##### Image 1: Assembly of all the parts to make the Magic Box. 


After the box has been printed, carefully glue the individual pieces together. Then set the display screen and the button their the frames and secure them. 

Connect the accelerometer to the breadboard. Connect the pin labeled INT on the accelerometer to the A2 pin. Then run a wire from pin SDA to A4 on the Arduino. Next connect a pin labeled SCL on the accelerometer to A5 on Arduino. Then connect the accelerometer to the power rail?, and the GND pin the the ground rail? A schematic of this set up can be seen below.
[Here's the schematic](https://maker.pro/arduino/tutorial/how-to-interface-arduino-and-the-mpu-6050-sensor)

Then attach the display screen and button as seen in the schematic below. 

***insert schematic of display screen and button and add any info that you find pertinent to the assembly of the display screen and/or button*** 

Next attach the breadboard to the inside of the box after removing the sticker thing??? Then insert the battery pack and the arduino. 

Use the follow code:

***insert code here when it's finalized*** 

# Test Equipment
* Arduino board
* Diymore 6DOF MPU 6050 accelerometer
* Breadbaord

# Test Procedures

To determine the threshold for the sensor, use the ```accelgyro.getMotion6``` Arduino function and serial print the values of ax, ay, az, and the magnitude while the the accelerometer is laying flat on the table. Observe the values and determine the value that makes the magnitude of the acceleration vector =1 and then multiple by 2. This will be the threshold for the accelerometer. 
 Then practice shaking the accelerometer to make sure that a message is displayed after shaking it to ensure the threshold is set at an appropriate value. The threshold may need to be adjusted slightly by changing the value that makes the magnitude=1. 

# Test Results

For this particular project, the threshold value was found to be = 90*2 = 180. 

# Discussion

Random Ideas to be expanded upon when it's together
   * If only one dimension
      * Could be better by accounting for all three dimensions
   * If all three dimensions
      * Sometimes would go off when not supposed to, like being picked up
      * User may tilt device to see the screen better and device may go off at this motion


