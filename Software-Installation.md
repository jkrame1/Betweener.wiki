Download Teensyduino and a supported version of the Arduino IDE following the steps here:
https://www.pjrc.com/teensy/td_download.html

The basic steps to install Teensyduino on a Mac:
1. Download and install the latest version of Arduino (up to 1.8.5) from Arduino.cc
2. Move the Arduino application to a known location (the Applications folder on a Mac is an ideal location)
3. Open the Arduino application and close it again. (you must do this before installing Teensy)
4. Download Teensyduino
5. Run the Teensyduino installer. It will ask you to select the instance of Arduino that you just moved to your Applications folder. It will modify that application and add all of the Teensy-related information there.

Library dependencies:

1. Arduino MIDI library by FortySevenEffects:  https://github.com/FortySevenEffects/arduino_midi_library
    This Library is required only if you intend to operate the Betweener with DIN MIDI I/O. 
    You will most likely need to install this yourself if you intend to use it.  

2. ResponsiveAnalogRead by dxinteractive, version 1.2 or later:  
https://github.com/dxinteractive/ResponsiveAnalogRead
This library is used by the Betweener library for smoothing knob readings. 
You may need to install this yourself or update the version already in your Arduino installation.  

The Betweener library also depends on the Arduino library, the SPI library and the Bounce2 library, all included in the Teensy installation.

How to install the Betweener library:

Click “Clone or Download” and select “Download ZIP” from the menu.
Unzip the folder, change the name to “Betweener” and move all of the contents to the following location on a Mac: //Users/[user]/Documents/Arduino/libraries



