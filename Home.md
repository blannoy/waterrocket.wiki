#Water rocket electronics project

This is an arduino project to include an electronics payload in a water rocket.
The current implementation is based on:
* Arduino Pro Mini
* SD card module
* 10 DOF module with L3GD20, LSM303D, BMP180 (Gyro,Accelerometer,Compass,Altimeter)
* Servo

Aim of the project is to
* detect launch
* detect highest altitude
* trigger parachute release mechanism (based on servo)
* log everything to SD
