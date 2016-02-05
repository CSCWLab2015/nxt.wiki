## Tasks
* Recognize the bar-code on the plate.
* Check the DB to know the corresponding letter for the bar-code.
* Prints the letter.

## Bar-code recognition
Bar-code details can be found [here](https://github.com/CSCWLab2015/nxt/wiki/Barcode).

[Status Code](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes) notification about the status of the plate throughout the production life-cycle.

## Printing algorithm
### Motors
* Motor 1: forwards / backwards 
* Motor 2: up / down

## Sensors: needed to check errors and movements 
* Sensor 1:  Two calibration pressure sensors which helps in accuracy and correcting error for movement in Up/Down and Forward/backward . 
* Sensor 2:  Two color sensors which help to check if brick is picked up and placed on plate . 

## Expected errors
* Bricks are available in the ware house. Should be checked before Moto3 movement.
* Bricks are picked up from the warehouse. Should be checked after Moto3 movement.
* Brick is located on the plate. Should be checked after Moto3 movement. 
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
Moto3 (distance, power) 
error 1, 2, 3.

Challenge: set the moving distance to nipples count. 
Marked in Green are the indicators that should be utilized by the AR team. 