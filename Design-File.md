# Magic 8 - Box

## By: Abby Olaleye, Gracie Miller, and Rachel Rohrer
# Summary

The goal of this project was to build a Magic-8 Ball. The features it was supposed to have were to be controlled by an Arduino, detect when a user was shaking it, clearly display a random response when shaken, have a switch to turn the device on, and be protected by a visually pleasing outer case. Difficulties were mainly in merging various parts of code, as it was written in sections and combined later. The result is a gadget similar to that of a Magic-8 ball. Our project is a battery powered Magic-8 Box that runs on an Arduino. The Magic-8 box works similarly to a Magic-8 ball. It provides a message on an LED screen rather than on a die after being shook. Before the LED screen will display a message, the battery pack first needs to be attached to provide power to the device and the button needs to be pushed in order to turn the screen on.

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

### The Case

Using a design software (e.g Autodesk Inventor or Fusion) design a 3-D model of the box. The box can be printed at once without the top (which should be detachable) or in parts. Printing in parts is suggested as  re-printing one part is easier than re-printing the whole box should a print fail. 

Using a 3-D printer, print the box. It will act as a visually appealing case to hold and protect all of the components of this project. Pictures of the design of the box can be seen below. 

![](https://raw.githubusercontent.com/Rachel-Rohrer/BAE305-Project/master/Assembly%20of%20Magic%20Box%20parts.JPG)
*Image 1: Assembly of all the parts to make the Magic Box.*

![](https://raw.githubusercontent.com/Rachel-Rohrer/BAE305-Project/master/Display%20Screen%20side%20for%20case.JPG)
*Image 2: Side of the case designed to hold the display screen.*

![](https://raw.githubusercontent.com/Rachel-Rohrer/BAE305-Project/master/Battery%20pack%20side%20for%20case.JPG)
*Image 3: Side of the case designed to hold the battery pack, to ensure the batteries can be replaced if needed.*

![](https://raw.githubusercontent.com/Rachel-Rohrer/BAE305-Project/master/Bottom%20side%20for%20case.JPG)
*Image 4: Bottom of the case designed to easily fit the Arduino.*

After the box has been printed, carefully glue the base and side pieces together.

### The Accelerometer

Connecting the accelerometer to the breadboard involves several pins. First, connect the pin labeled INT on the accelerometer to the A2 pin. Then run a wire from pin SDA to A4 on the Arduino. Next connect a pin labeled SCL on the accelerometer to A5 on Arduino. Finally, connect the accelerometer pin labeled VCC to the power rail of the breadboard and the pin labeled GND the the ground rail.

![](https://github.com/Rachel-Rohrer/BAE305-Project/blob/master/Accelerometer%20schem.png)
*Image 5: Schematic of the accelerometer.*
##### Source: Sanjeev, A. (2018, March 21). A review of basic IMU sensors that work with Arduino, and how to interface Arduino with the best sensor available. Retrieved from: https://maker.pro/arduino/tutorial/how-to-interface-arduino-and-the-mpu-6050-sensor.

### The Display Screen

Connect 3.3V Vin to the Arduino, and GND to Ardunio GND. Connect the following pins accordingly:
* D/C connects to the SPI data/command select pin (Digital 8)
* RST connects to the TFT reset pin (Digital 9)
* CS connects to the SPI Chip Select pin (Digital 10)
* MOSI connects to SPI MOSI (Digital 11)
* CLK connects to SPI clock (Digital 13)

![](https://raw.githubusercontent.com/Rachel-Rohrer/BAE305-Project/master/Display%20Screen%20Wiring.jpg)

Afterwards, install three Arduino libraries needed to run the code: Adafruit_GFX, Adafruit_ZeroDMA and Adafruit_ST7735 libraries. Use example "graphictest" under Adafruit_ST7735 and edit to fit code need.

### The Button

As the button has to be on the outside of the case, it must be attached to the rest of the device via wires instead of being directly inserted onto the breadboard. It's recommended that tape or some other tool be used to secure the button to the wires.
Using a wire with both a female and male end, connect one pin on the button to pin1 on the Arduino. Connect the other pin to the ground rail on the breadboard.

##### Source for code: User/Osgeld. (2012, July 15). Arduino Forum. Topic: Push Button as On/Off Switch

### The Code

Download libraries Arduino GFX Library, Adafruit_ZeroDMA, Arduino ST7735, I2Cdev, and MPU6050.
Upload the following code onto the Arduino:
```
// The base code for the accelerometer was writen by Jeff Rowberg, is part of the public domain, and can be found [here](https://github.com/jrowberg/i2cdevlib).

// I2Cdev and MPU6050 must be installed as libraries, or else the .cpp/.h files
// for both classes must be in the include path of your project
#include "I2Cdev.h"
#include "MPU6050.h"

// Arduino Wire library is required if I2Cdev I2CDEV_ARDUINO_WIRE implementation
// is used in I2Cdev.h
#if I2CDEV_IMPLEMENTATION == I2CDEV_ARDUINO_WIRE
    #include "Wire.h"
#endif

// class default I2C address is 0x68
// specific I2C addresses may be passed as a parameter here
// AD0 low = 0x68 (default for InvenSense evaluation board)
// AD0 high = 0x69
MPU6050 accelgyro;
//MPU6050 accelgyro(0x69); // <-- use for AD0 high

int16_t ax, ay, az;

 String ReplyArray[12] = {
  "Yes! For sure", "Nope. Never", "Maybe?", "Stop shaking me", "Would you ask a paper fortune teller that?",
  "Oh definitely not", "Abso-freaking-lutely", "I'm not sure, but I believe in you!", "You should have learned that in EE305", 
  "Ask Dr. Dvorak", "Ask Toby-I mean Robbie", "6d 61 64 65 20 79 6f 75 20 6c 6f 6f 6b 20 68 61 68 61"
};                      //the array of possible replies

float threshold = (90*2);  //threshold the sensor must surpass to activate reply
String Reply;

#define LED_PIN 13
bool blinkState = false;

const int buttonPin = 1;      // button connected to pin 1
const int displayScreen = 13; // display connected to pin 13

int button;                   // the button is variable
int oldButton = 0;            // the button's initial state is zero
int state = 0;

#include <Adafruit_GFX.h>    // Core graphics library
#include <Adafruit_ST7735.h> // Hardware-specific library for ST7735
#include <Adafruit_ST7789.h> // Hardware-specific library for ST7789
#include <SPI.h>

#ifdef ADAFRUIT_HALLOWING
  #define TFT_CS        39 // Hallowing display control pins: chip select
  #define TFT_RST       37 // Display reset
  #define TFT_DC        38 // Display data/command select
  #define TFT_BACKLIGHT  7 // Display backlight pin
#else
  // For the breakout board, you can use any 2 or 3 pins.
  // These pins will also work for the 1.8" TFT shield.
  #define TFT_CS        10
  #define TFT_RST        9 // Or set to -1 and connect to Arduino RESET pin
  #define TFT_DC         8
#endif

// For 1.44" and 1.8" TFT with ST7735 (including HalloWing) use:
Adafruit_ST7735 tft = Adafruit_ST7735(TFT_CS, TFT_DC, TFT_RST);

float p = 3.1415926;

const int ACC = A1;     //the accelerometer is connected to pin A1

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
void setup(void) {
    // join I2C bus (I2Cdev library doesn't do this automatically)
    #if I2CDEV_IMPLEMENTATION == I2CDEV_ARDUINO_WIRE
        Wire.begin();
    #elif I2CDEV_IMPLEMENTATION == I2CDEV_BUILTIN_FASTWIRE
        Fastwire::setup(400, true);
    #endif

 pinMode(buttonPin, INPUT);
 pinMode(displayScreen, OUTPUT);

    // initialize serial communication
    Serial.begin(38400);

    // initialize device
    Serial.println("Initializing I2C devices...");
    accelgyro.initialize();

    // verify connection
    Serial.println("Testing device connections...");
    Serial.println(accelgyro.testConnection() ? "MPU6050 connection successful" : "MPU6050 connection failed");

    // configure Arduino LED pin for output
    pinMode(LED_PIN, OUTPUT);

#ifdef ADAFRUIT_HALLOWING
  // HalloWing is a special case. It uses a ST7735R display just like the
  // breakout board, but the orientation and backlight control are different.
  tft.initR(INITR_HALLOWING);        // Initialize HalloWing-oriented screen
  pinMode(TFT_BACKLIGHT, OUTPUT);
  digitalWrite(TFT_BACKLIGHT, HIGH); // Backlight on
#else
  // Use this initializer if using a 1.8" TFT screen:
  tft.initR(INITR_144GREENTAB);      // Init ST7735R chip, green tab

#endif

  uint16_t time = millis();
  tft.fillScreen(ST77XX_BLACK);
  time = millis() - time; 

//  // large block of text
//  testdrawtext(Reply, ST77XX_WHITE);
//  delay(1000);
 
}
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
void loop() {

// tft.invertDisplay(true);
//  delay(500);
//  tft.invertDisplay(false);
//  delay(500);

button = digitalRead(buttonPin);
 if(button && !oldButton)      // same as if(button == high && oldbutton == low)
 {                             // ^comment from forum I got the code from. think it means
                                   // the button used to be inactive and is now active
                                   // so the button was pushed
   if(state == 0)              // if the state was "off"
   {
      testdrawtext(Reply, ST77XX_WHITE);
     state = 1;                // turns the state "on"
   }
   else                        // if the state was "on"
   {
     tft.fillScreen(ST77XX_BLACK);
     state = 0;                // turns the state "off"
Serial.print ("Working");
   }
   oldButton = 1;              // changes button's state from 0 to 1. becomes the "old" state
 }
 else if(!button && oldButton) // same as if(button == low && oldbutton == high)
 {                             // ^from forum. based on the if statement, think it means
                                   // the button used to be active and is now inactive
                                   // so the button was released
   oldButton = 0;              // returns the button state to its initial state
 }

    // read raw accel/gyro measurements from device
    accelgyro.getMotion6(&ax, &ay, &az);

 Reply = ReplyArray[random(12)];           //assigning "Reply" variable to be random choice from array
if (sqrt(ax^2+ay^2+az^2) > threshold){
  
  Serial.println (Reply);                        //printing "Reply" if sensor reads beyond threshold
  testdrawtext(Reply, ST77XX_WHITE);
    delay (1500);
}

    #ifdef OUTPUT_READABLE_ACCELGYRO
        // display tab-separated accel/gyro x/y/z values
        //Serial.print("a/g:\t");
        //Serial.print(ax); Serial.print("\t");
       // Serial.print(ay); Serial.print("\t");
       // Serial.println(az); Serial.print("\t");

       // delay (1000);
    #endif
  
    // blink LED to indicate activity
    blinkState = !blinkState;
    digitalWrite(LED_PIN, blinkState);
}

void testdrawtext(String text, uint16_t color) {
  tft.fillScreen(ST77XX_BLACK);
  tft.setCursor(0, 30);
  tft.setTextSize(2);
  tft.setTextColor(ST77XX_YELLOW);
  tft.setTextWrap(true);
  tft.print(text);

}

void mediabuttons() {
  // play
  tft.fillScreen(ST77XX_BLACK);
  delay(500);
 
}
```
### Build

Set the display screen and the button in their the frames and secure them. They can be secured with tape or glue. Next attach the breadboard to the inside of the box. This can be done with the adhesive back that comes with the breadboard. Remove the wax paper that protects the adhesive and place the board on the inside of one of the side walls. Then insert the battery pack into its pocket on the back wall and the Arduino onto the base plate. 

# Test Equipment
* Arduino board
* Diymore 6DOF MPU 6050 accelerometer
* Adafruit 1.44" Color TFT LCD Display with MicroSD Card breakout - ST7735R
* Breadbaord

# Test Procedures

To determine the threshold for the sensor, use the ```accelgyro.getMotion6``` Arduino function and serial print the values of ax, ay, az, and the magnitude while the the accelerometer is laying flat on the table. Observe the values and determine the value that makes the magnitude of the acceleration vector =1 and then multiple by 2. This will be the threshold for the accelerometer. 
Then practice shaking the accelerometer to make sure that a message is displayed after shaking it to ensure the threshold is set at an appropriate value. The threshold may need to be adjusted slightly by changing the value that makes the magnitude=1. 

# Test Results

After experimentation, we found that the threshold value for this project is = 90*2 = 180. 

# Discussion

After testing the accelerometer, building the box, and assembling all of the components, you should be left with a Magic-8 Box that will sense when it is being shook and in reaction, display a random response on the LED screen.

The design being a box rather than a ball is efficient in both storage and manufacturing. A box is much easier to construct than a ball and the components fit inside nicely as all the components are roughly rectangular shaped. The easier manufacturing saves time and money and would allow the boxes to be produced at a faster rate. If the boxes were to be mass produced, they would pack much better than balls would during shipping. This would make them less expensive to transport as less space is being wasted.

A limitation of the box is that it's very difficult to get to the components after they are assembled and placed inside. The box is big enough for everything to fit, but the many wires cramp the space and it's hard to see through them. Also, as some of the components are attached with adhesives to the inside, it's difficult to access the components after assembly. This makes troubleshooting a chore. Also, as the device's batteries must be replaced every so often. Removing the battery pack is made easier by the pocket in the back wall that the battery pack rests in, but it's made difficult by the mass of wires. Care must be taken not to unplug any wires when changing batteries.

Another limitation of the box is that the display screen wraps text to the next line without regard to maintaining whole words. So, a response will display, but sometimes the words are cut off and continued on the next line. While it is still possible to understand what the box is saying, it makes the device slightly less user friendly as extra steps must be taken to read the response.

One way that the design could be improved upon is by making the box bigger. This would solve the limitation of there being little free space available once all of the components are inside. If the box were slightly larger, the components would fit easier and be more easily accessible in the case that a part need to be replaced.

The design could also be improved in terms of code rather than construction. We made alterations to the code during design to make the text appear bigger, in a different part of the display screen, and a different color. Further alterations could be made to make sure words are not cut off when displaying the response. So instead of simply wrapping the string of characters, the code could account for how much space is available on the line and wrap when the next word is longer than the space left.

Along with basic improvements, creative alterations are very possible with this design. We initially attempted to make the Magic-8 Box display a random response in reaction to a voice command. There are microphones available that are compatible with Arduino to achieve this. Unfortunately, we could not pursue this route as the microphones were above our budget and the coding necessary would put us outside our time frame. With a higher budget and more time, voice activation would make this project even more unique. The limits of ways the box can give a response is limited only by the amount of existing sensors that can fit inside a small box.