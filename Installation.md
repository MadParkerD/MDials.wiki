### Windows:
1. Install the Arduino IDE (Pay attention to where this installs, you will need to know later).
2. Download the Arduino midi library via the library manager. ![](https://raw.githubusercontent.com/FortySevenEffects/arduino_midi_library/master/res/library-manager.jpg) Image from https://github.com/FortySevenEffects/arduino_midi_library
3. Navigate to your Arduino sketch folder (usually C:\Users\<windows username>\Documents\Arduino).
4. Clone this repository https://github.com/MadParkerD/MDials.git
5. Connect hardware as per the following images.
![](https://i.imgur.com/pDuSRoT.jpg)
![](https://i.imgur.com/KJzsXG3.jpg)
6. Connect your Arduino to your computer. 
7. Open Arduino ide.
8. Open this repo as a sketch, specifically mdials-source.ino.
9. Edit the sketch to correspond with your board/setup. For most people this means setting the number of potentiometers used.
10. Upload the sketch
11. Install dfu-programmer https://dfu-programmer.github.io/
This may take some doing, as compatability broke in windows 10.
At minimum this requires that you install the [libusb-win32 driver](https://sourceforge.net/projects/libusb-win32/), and download the latest windows release. Installing libusb can be done in several ways but I recommend https://zadig.akeo.ie/ which is by far the easiest way I have found to do this. This will require a system restart. 
Everything contained in the dfu-programmer release should be copied to the scripts directory in this git checkout.
12. Run the Downloads.bat file located in the scripts directory (requires powershell). This will prompt you for which board you have. If you are unable to identify which chip is used DO NOT FLASH ANYTHING USING THESE SCRIPTS. Alternatively provide your own firmwares and rename them arduino-serial.hex and arduino-midi.hex. 

See: 

https://github.com/ddiakopoulos/hiduino/tree/master/compiled_firmwares 

https://github.com/arduino/ArduinoCore-avr/tree/master/firmwares/atmegaxxu2

13. Bridge the two dfu pins labeled in step 5.
14. Open device manager and look for an "Unknown Device" under universal serial bus devices, then "install" the libusb-win32 driver for that device.
15. THERE IS SOME RISK INVOLVED IN THIS STEP. I take no responsibility for bricked devices resulting from running these scripts, so run them AT YOUR OWN RISK. Run the install-midi.bat script in the scripts directory (This will make your arduino unable to connect via serial until the install-serial.bat script is run)
16. DONE! Your Arduino should now be a class complaint midi device!


