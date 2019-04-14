# For setting up the robot with the new CanTalons

1. Connect to the RoboRIO, using USB-B a.k.a. a printer cable (Wi-Fi should work)
2. Open up the web dashboard on the robot. The address should be http://roborio-1504-frc.local/
3. The roborio's dashboard should show CanTalons as being connected. If it doesn't, run the Phoenix LifeBoat tool
4. Make sure that the order of CanTalons for drive is 10 11 12 13 : FL BL BR FR. Should be counter-clockwise
5. You should be able to set CanTalon ID from the web dashboard. There is an option to make the lights flash
6. Flash a talon, figure out which one it is, and assign it the ID that we want based on the map
7. Save the ID, and move on to the next one