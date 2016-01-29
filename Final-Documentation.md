# Final product documentation

## Printer and Brick warehouse assembly

Our final assembly for printer and warehouse ha several sensors namely color and pressure sensors to check for error and to calibrate the printer head properly every time it starts printing. We have made the structure stable by adding additional bricks to structure. Below picture shows the overall assembly of printer .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/Printer_final_1.1.jpeg)

Calibration was main issue for our printer head, Every time we had to check if the head is having proper distance to pick up the brick and place on top of plate . So for this issue we used a pressure sensor attached to printer head , which moves up and down and can calibrate the initial point and for each movement a error is added up . But with pressure sensor we avoid this error accumulating and creating error while picking up brick or placing on top of plate. Below picture shows the sensor used for printer head .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/Printer_final_1.2.jpeg)

Second calibration issue was with horizontal movement of printer head on the bridge of printer . Here also the error was getting added up each time the test was performed for horizontal movement of printer , So we again added pressure sensor to set the initial point for printer when it starts movement . we count the rotation of wheel get the number of steps it moved and calibrate the pressure sensor to detect the initial position of the horizontal movement of printer. Below image shows the sensor .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/Printer_final_1.3.jpeg)


