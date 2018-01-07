# JAVA

RoboLight uses the NeoStrip library to communicate with the Arduino. Most commands on the Java side of the code are modeled after Adafruit's. Commands that are used in Java are as follows:

-NeoStrip()
Constructor for the Led Strip

-setPixel()
Sets the color of a specific pixel (zero indexed!)

-fill()
Fills the entire LED strip with a specific color

-show()
Updates the buffer that controls what data the Arduino receives

## Installation

The Java libraries are installed just like the TalonSRX libraries are.
After installing the Wpilib libraries, navigate to C:\Users\USER\wpilib\user\java\lib
Copy the NeoStrip.jar file into the folder.
In Eclipse, right click on the project, go to build path, then click on Configure Build Path
Navigate to Libraries, Add External Jar, then add the .Jar placed in the folder up above.

Follow the instructions in the Arduino code to update it to your team's IP addresses.
You will need an Arduino, and Arduino Ethernet shield, and a case (optional) to set up the system, plus wires/soldering of your choice. Use Adafruit's tutorial to set up the wiring. https://learn.adafruit.com/adafruit-neopixel-uberguide/basic-connections

Follow the tutorial and install the Arduino libraries as it suggests to. If the Ethernet libraries are not installed on the Arduino for whatever reason, find them and install them.

A video of a demo yellow Theatre Chase:
https://youtu.be/ix_5R-QS_1k
Please excuse the duct tape holding the lights on, this was an offseason robot. :)

