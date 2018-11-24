Detailed build instructions can be seen here: https://github.com/jkrame1/Betweener/blob/master/hardware_design/Building%20a%20Betweener.pdf

Updated Build images can be found here: https://github.com/jkrame1/Betweener/tree/master/hardware_design/Betweener%20Build%20Images

For more details, please see the following images in this Google Drive for a set of annotated workshop images:
https://drive.google.com/drive/folders/1HNCWIf_BbpKtIab1m106X4hR9aO-rqdQ?usp=sharing


NOTE!!!! - WARNING!!! The Betweener only needs +5V and can run directly off the USB connection. If you want to use the **Eurorack power header** or a 9V battery you **must cut** the tiny trace between Vin and VUSB on the bottom of the Teensy and put the power jumper in the top position. WARNING!!! - Applying +12v from your Eurorack power supply without cutting this trace risks connecting the Betweener's voltage regulator to your computer's +5V USB! ........bad bad smoke smoke smoke.....
![](https://www.pjrc.com/teensy/card7b_rev1.png)