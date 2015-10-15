# Construction of Joystick
https://sites.google.com/a/cornell.edu/goldberg-js/
# Sensors and Joystick Board
# Calibration
1. Set the Radius Voltage to 1 and both centers to 0.
2. Set the X and Y centers by leaving the joystick untouched, then recording the X and Y positions. Divide these by 100, and set them to the centers respectively. This is the raw sensor information.
3. Unscrew the back nut so that the micro translator can easily move the joystick, and do so smoothly.
5. The next steps can now be conducted significantly faster using calib_gui.
4. Move the joystick in a circle - using calib_gui, select the appropriate portion of the data. calib_gui will automatically fit a circle and determine the position of the machined circle's center relative to the joystick. 
5. Adjust as needed.
5.

#sbRIO Setup
1. If sbRIO is not being recognized, connect to main router.
2. Run NI Network Browser (from IE) and wait until available.
3. Launch NI Max to configure sbRIO software if needed. Make sure to add Network Stream and Web Access packages in addition to the default NI software components.
4. Once software is added, you can connect to the computer.
