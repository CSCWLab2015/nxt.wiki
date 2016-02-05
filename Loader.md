## Tasks
* load plate from plates warehouse 
* fix plate on conveyor by forklift 
* move plate forward for printing
* unload plate from conveyor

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
* loading motor move back to its initial position. Should be checked by sensor 1.
* Plates are available in plates warehouse. Should be checked by sensor 2.
* forklift move back to its initial position. Should be checked by sensor 3.
* plate is successfully fixed in conveyor. Should be checked by sensor 4.
* conveyor moves backwards to its initial position. Should be checked by sensor 5.

[Errors code](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes) occurred throughout the production lifecycle.