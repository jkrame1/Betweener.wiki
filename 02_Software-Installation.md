
# The basic steps to install Teensyduino on a Mac:
1. Download and install the latest version of Arduino (up to 1.8.5) from Arduino.cc
2. Move the Arduino application to a known location (the Applications folder on a Mac is an ideal location)
3. Open the Arduino application and close it again. (you must do this before installing Teensy)
4. Download [Teensyduino](https://www.pjrc.com/teensy/td_download.html)
5. Run the Teensyduino installer. It will ask you to select the instance of Arduino that you just moved to your Applications folder. It will modify that application and add all of the Teensy-related information there.
6. Quit the Teensyduino installer and open Arduino.

# How to install the Betweener library:

On the main page of the Betweener [repository](https://github.com/jkrame1/Betweener), click “Clone or Download” and select “Download ZIP” from the menu.
Unzip the folder, change the name to “Betweener” (removing the "-master" and move all of the contents to the following location on a Mac: //Users/[user]/Documents/Arduino/libraries

# Library dependencies:
Follow the same procedure to install these custom libraries as you used for the Betweener installation:
 
1. Arduino MIDI library by FortySevenEffects:  https://github.com/FortySevenEffects/arduino_midi_library
    This Library is required only if you intend to operate the Betweener with DIN MIDI I/O. 
    You will most likely need to install this yourself if you intend to use it.  

2. ResponsiveAnalogRead by dxinteractive, version 1.2 or later:  
    https://github.com/dxinteractive/ResponsiveAnalogRead
    This library is used by the Betweener library for smoothing knob readings. 
    You may need to install this yourself or update the version already in your Arduino installation.  

The Betweener library also depends on the Arduino library, the SPI library and the Bounce2 library, which are all included in the Arduino and Teensy installations.

# How to use:

Include the Betweener library in your sketch:               #include <Betweener.h>
Make a Betweener object, “b”, at the top of the sketch:     Betweener b;
Call the begin() method for "b" in your setup function:     b.begin();

Now you are ready to use the Betweener library to specify what the Betweener should do in the main loop.  As a simple example, you might read the knob values on the Betweener and output those (scaled) to the CV outputs:

***

`/*`

`This code reads the Betweener Knobs and sends`
`corresponding scaled CV out`

`*/`

`//include the Betweener library`

`#include <Betweener.h>`

`//make a Betweener object. anytime you want to talk to the Betweener`

`//using the library, you will start by using the name "b."`

`Betweener b;`

`void setup() {`

`//the Betweener begin function is necessary before it will do anything`

`b.begin();`

`}`

`void loop() {`

`//these lines read each knob, scale the value, and write a CV`

`b.writeCVOut(1, b.readKnobCV(1));`

`b.writeCVOut(2, b.readKnobCV(2));`

`b.writeCVOut(3, b.readKnobCV(3));`

`b.writeCVOut(4, b.readKnobCV(4));`


`delay(10);`

`}`

***


### ****NOTE: Because the Betweener library uses USB midi, you need to must set up the Arduino IDE to expect USB MIDI even if you don’t use it in your sketch. To do this, you simply go to the main menu bar in Arduino and select Tools->USB Type->[any that includes MIDI]. I usually select “Serial + MIDI”. If you do not see this option on the menu, make sure that you have selected “Teensy 3.1/3.2 from the Tools->Board menu. 

