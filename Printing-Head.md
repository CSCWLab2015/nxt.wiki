## Tasks
* Recognise the barcode on the plate.
* Check the DB to know the corresponding letter for the barcode.
* Prints the letter.

## Barcode recognition
* [Barcode](https://github.com/CSCWLab2015/nxt/wiki/Barcode) details can be found here

[Status Code](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes) notificate about the status of the plate throughout the production lifecycle.

## Corresponding letter for the barcode
* Coming Soon

## Printing algorithm
### Motors
* Motor 1: forwards / backwords
* Motor 2: left / right
* Motor 3: up / down

## Sensors: needed to check errors and movements 
* Sensor 1:
* Sensor 2:

## Expected errors
* Bricks are available in the ware house. Should be checked before Moto3 movement.
* Bricks are picked up from the warehouse. Should be checked after Moto3 movement.
* Brick is located on the plate. Should be checked after Moto3 movement. 
* Brick is in the write location. Should be checked at the end of SetBrick(i,j)

[Errors code](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes) occurred throughout the production lifecycle.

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