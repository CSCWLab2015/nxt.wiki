## Tasks
* Recognize the bar-code on the plate.
* Check the DB to know the corresponding letter for the bar-code.
* Prints the letter.

## Motors
* Motor 1: forwards / backwards movement on the bridge .
* Motor 2: up / down of printer head to pick up and place bricks.

## Sensors: needed to check errors and movements 
* Sensor 1:  Two calibration pressure sensors which check accuracy and correct error for movement in Up/Down and Forward/backward direction. 

Calibration is the main issue to the printing head. Every time it has to check if the head has proper distance to pick up the brick and place on top of plate. A pressure sensor is used here, which moves up and down and can calibrate the initial point. 

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/vinay 2.jpeg)

Second calibration issue is in horizontal movement of printer head on the bridge of printer. A pressure sensor is added here to set the initial point for printer when it starts movement. It count the rotation of wheel, get the number of steps it moved and calibrate the pressure sensor to detect the initial position of the horizontal movement of printer.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/vinay%201.jpg)

* Sensor 2:  Two color sensors to check if brick is picked up and placed on plate . 

Two color sensors attached to printer head and warehouse check for error occurring during print operation. When brick is available, the printer head picks up brick and color sensor checks and confirms its availability. Next the printer head prints the brick on the plate and the color sensor attached to printer head checks if the brick is printed rightly.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/ColorSensor.jpeg)

## Expected errors
* Bricks are available in the ware house. 
* Bricks are picked up from the warehouse. 
* Brick is located on the plate. 
* Brick is in the write location. Should be checked at the end of SetBrick(i,j)

[Errors code](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes) occurred throughout the production life-cycle.

## Input array
1= brick, 0= no brick
```
0 0 1 0 0
0 1 0 1 0
1 1 1 1 1
1 0 0 0 1  	
```

## Methods
* Boolean WriteLetter(input array)
Iterates on the input array. When it finds 1 is calls the method SetBrick (i,j) 
When there are no more once in the array, then the letter is printed.
Progress indicator: After each brick is printed, the progress indicator should be updated.

* Void SetBrick (i,j) 
Moto1 (distance, power)
Moto2 (distance, power) 
error 1, 2, 3.

Challenge: set the moving distance to nipples count. 
Marked in Green are the indicators that should be utilized by the AR team. 

##Overview Image

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/vinay%203.jpeg)