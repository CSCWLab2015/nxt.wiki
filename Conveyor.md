## Tasks
* load plate from plates warehouse 
* fix plate on conveyor by forklift 
* move plate forward for printing

## Barcode recognition

A unique barcode is provided for every plate in the production line. This tag identifies the work piece at each state, and ensures proper information forwarding. 
Barcode details can be found [here](https://github.com/CSCWLab2015/nxt/wiki/Barcode).

## Printing algorithm
### Motors
* Motor 1: the loading motor pushes up to provide one plate from plate-warehouse, then goes back to the starting point.
* Motor 2: the forklift moves down to fix the plate on conveyor, then the forklift would go back to its initial position. 
* Motor 3: another motor controls the conveyor to move forward, sending the plate to printer then move backwards.

## Sensors: needed to check errors and movements 
* Sensor 1: a touch sensor applies to make sure the motor 1 comes back to the right position precisely.
* Sensor 2: a sonar sensor update the system that the inventory had been successfully moved by measure the depth of plate warehouse.
* Sensor 3: a touch sensor applies to make sure the motor 2 (forklift) comes back to the right position precisely.
* Sensor 4: a color sensor scan the barcode on plate, if a mistake is detected, the server would immediately arrange another one from warehouse.
* Sensor 5:  a touch sensor applies to make sure the motor 3 comes back to the right position precisely.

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