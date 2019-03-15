# Methods of the Betweener class:

## System
**begin();** Must be called in the setup function in the Arduino IDE in order to start the Betweener.

## Read Knobs
**readKnob(int channel);** Returns the current value of the knob as a smoothed 10-bit number in the range of 0 - 1023, argument is the knob number.

**readKnobRaw(int channel);** Reads the selected knob without smoothing. Returns a 10-bit number in the range of 0 - 1023, argument is the knob number.

**readKnobMIDI(int channel);**  Returns the current value on the selected Knob as a smoothed MIDI-CC-compatible number in the range of 0-127, argument is the knob number.

**readKnobCV(int channel);**  Returns the current value on the selected Knob as a smoothed 12-bit-compatible number in the range of 0-4095, argument is the knob number.


## Read CV Inputs
**readCV(int channel);** Returns the current value of the CV input as a smoothed 10-bit number in the range of 0 - 1023.

**readCVInputMIDI(int channel);**  Returns the current value on the selected CV Input as a smoothed MIDI-CC-compatible number in the range of 0-127, argument is the CV input number.

## Check Triggers
**triggerRose(int channel);** Checks the selected Trigger. Returns true if the signal on the selected trigger went HIGH since the last reading.

**triggerFell(int channel);** Checks the selected Trigger. Returns true if the signal on the selected trigger went LOW since the last reading.

**triggerHigh(int channel);** Checks the selected Trigger. Returns true is the signal on the selected trigger is HIGH.

**triggerLow(int channel);** Checks the selected Trigger. Returns true if the signal on the selected trigger is LOW.

## Write CV Outputs
**writeCVOut(int channel, int value);** Writes a voltage in the range of 0v - 5v on the selected CV output. Value is a 12-bit number in the range of 0 - 4095.

## Data Member Names
**currentCV1, currentCV2, currentCV3, currentCV4