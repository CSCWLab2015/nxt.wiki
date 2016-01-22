## Tasks
* Recognise the barcode on the plate.
* Check the DB to know the corresponding letter for the barcode.
* Prints the letter.

## Barcode recognition
* Coming soon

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

Errors occurred throughout the production lifecycle.
901: Bluetooth communication error
902: Job could not be started
910: Brick is not available in the ware house to be used in printing
911: Brick is not picked up by the printer head from the bricks warehouse
912: Brick is not plugged to the plate (still in the head).
913: Brick is not plugged to the correct position on the plate.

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

Void SetBrick (i,j) error 4
Moto1 (distance, power)
Moto2 (distance, power)
		Moto3 (distance, power) error 1, 2, 3.

Challenge: set the moving distance to nipples count. 
Marked in Green are the indicators that should be utilized by the AR team. 
