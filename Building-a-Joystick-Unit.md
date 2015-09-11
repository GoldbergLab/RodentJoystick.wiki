# Construction of Joystick
https://sites.google.com/a/cornell.edu/goldberg-js/
# Sensors and Joystick Board
# Calibration
1. Set the Radius Voltage to 1 and both centers to 0.
2. Set the X and Y centers by leaving the joystick untouched, then recording the X and Y positions. Divide these by 100, and set them to the centers respectively. This is the raw sensor information.
3. Unscrew the back nut so that the micro translator can easily move the joystick, and do so smoothly.
4. Now move the joystick back and forth, and in the process, determine the y range. Re-position the joystick so that it is in the center. Do the same for the x position.
5. Now record data collection, fitting a circle to the joystick trajectory. Set radius voltage to the circle's radius.

#sbRIO Setup
1. If sbRIO is not being recognized, connect to main router.
2. Run NI Network Browser (from IE) and wait until available.
3. Launch NI Max to configure sbRIO software.
