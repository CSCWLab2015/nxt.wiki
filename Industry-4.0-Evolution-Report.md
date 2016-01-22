### Design

**Old design**

The problem mainly is that components have no autonomous communication with each other. All components are programmed predefined tasks and executed. The produced component didnt had any idea which stage it’s in the production and what's happening. If there is something wrong it’s hard to detect at the real time scenario and help AR simulate the production.

**New design**

The mainly improvement is utilizing Industry 4.0 Architecture, Each major component is made to be self-aware of its task, what it is doing and the current state it is in .By implementing barcode facility in main components, sensors read the barcode and update the current state in database and inform the other component what needs to be done 

For example : In printing stage of production , the printing plate has barcode telling the printer head that it has arrived in place and you can start printing. The printer updates its status to print by communicating with server. The barcode in printing plate will inform printer head what letter needs to be printed on. After successful printing operation the printhead and plate updates its status that letter is printed and it's ready to move to storage area to the conveyer system. Here conveyer system also has barcode to update its status.

### Main Components

**Printer Head**

The printer head is responsible for getting bricks from the brick warehouse and put it in the correct place on the plate. It moves in 2D to get the brick from the bricks warehouse and to reach the correct location on the top of the plate. Then the print head moved up and down to fix the brick on the top of the plate. This is the main functionality. In addition to this there should be error recognition, for example the printer head should notice if the prick is not fixed on the plate, or if it did not successfully pick up a brick from the bricks  warehouse. The printer head should also communicate with other components of the production line to know what actions should be executed. 

**Conveying belt**

This belt connects the whole production line. It carries one the plate from the plates warehouse and then moves the plate to the printer head. Then after the printing is done, the conveying belt moves the plates out of the production line. 

**Plates warehouse**

The plates warehouse contain the plates that will be used to they the letter on. The plates are of size 6*8. Each plate has a unique barcode. This barcode is used to uniquely detect and direct the plate throughout the whole production cycle. The plates warehouse should maintain the count of available plates in it. The count should be updated when new plates are added to the warehouse. Each time plates are being added, the count should be updated using a button attached to the bricks warehouse. The plates are added manually to the warehouse. The plates are moved from the warehouse to the production line using an arm. 

**Bricks warehouse**

The warehouse has all the bricks that will be used for typing the letter. The bricks are of 1*1 size and all have the same color. The bricks warehouse should maintain the count of available bricks in it. The count should be updated when new bricks are added to the warehouse. Each time bricks are being added the count should be updated using a button attached to the bricks warehouse. This count will help to decide whether there are enough bricks to type a letter or not. The bricks are added manually to the warehouse. The printhead should pick up the bricks one by one based on the printing needs.

### Initial Model
	
Image 1: General Model 
Naming convention to follow the Image 1 below 
NXT 
N1 -> Conveyer NXT
N2 -> Crane NXT
N3 -> Printer NXT

Color Sensors
S1 -> Conveyer Sensor
S2 -> Printer Sensor
S3 -> WareHouse Sensor

Database
DB1 -> Plates State
DB2 -> Warehouse State
DB3 -> Printer State

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/system_design_1.jpg)

In the above image , We can see that first in SWH (Supply warehouse) all the plates are stacked and in DB2 the state of Supply warehouse is maintained . when production starts the assembly containing NXT N1, N2 picks up the plate and put on the conveyer , The conveyer NXT N1 and N2 can move to do this. The plate has color barcode which is sensed by color sensor S1 which sends the updated state of plate to DB1 that plate is on conveyer assembly.

In the next stage the plate updates the sensor it's ready to move to printing area , S1 sensor updates DB1 ,The plate arrives at printing area then the sensor at S1 gets the update that plate is ready for printing by reading barcode. NXT N3 starts printing by contacting server and updating its status . This is stored in DB3 .  Each time the printer picks up from BWH ( Bricks warehouse) the status is updated in DB3 of number of available bricks and state of printer head.

In the third stage , The plate updates its status to alphabet printed which will be sensed by S2 and ready to move the plate to Storage warehouse . In DB4 all the storage warehouse state is updated and plate DB1 is updated as ready for shipping .

### First iteration: 20 Nov. 2015

Initial Prototype with lego parts is in Image 2

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_1.1.png)

The prototype assembly has two motors to move it on the horizontal way and to move vertically to pick up the lego bricks . Image 2 close view with NXT connected to two motors for operation 

Image 2:

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_1.2.png)

### Second iteration: 27th of Nov. 2015

We got to know we have to check for all the faults that may occur during production .

One fault may be when the number of bricks available from supply line gets over or stuck in between .

Solution : We decided that we will sense the presence of the bricks in the assembly line , This requires us to use color sensor to detect bricks . But we also thought it would be good to count the bricks before it starts at assembly line .
For this we were thinking of some mechanism to detect n count number of bricks when they are loaded to supply line.

Below is the prototype we made to detects the bricks entering with pressure sensor.


Printer SW:
the programming was done as a command by command to move the motor up or down to pick a brick. 

Printer HW:
The printer was enhanced to move in 2D, however it is not accurate to move for short distances due to using wheels for movement. Moreover the printer arm that picks up the brick and prints it to the plate, was not accurate as well. we had to to multiple tries to pick up one brick. 

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/brick_counter_1.1.jpg)
![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/brick_counter_1.2.jpg)

We also added wheels to the first prototype and improved with more flexibility for movement.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_2.1.jpg)
![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_2.2.jpg)

### Third iteration: 4th of Dec, 2015 

Printer HW:

We made progress in our HW prototype in printer to pick up lego brick and place it on the printing plate. In the third iterations, we changed the wheels that were used in the second iteration to move the printer with gears and rack gears. This gave us stability and more accuracy in the movement of the printer. But we faced the below challenge:

The stability of the printhead while placing the brick on the printing plate. 

1st solution : we managed to place brick by putting and holding the printhead manually , but this should be solved with new parts. We manually held printhead while it was applying pressure to place brick , since without holding the printhead would fall back.

2nd solution: we made the printhead heavier by adding big bricks with printhead assembly. But this didn't solve out the problem, the printerhead was still not stable. 

3rd Solution; we added parts to the printerhead, so that it would be attached form up and down to the rack gears. This increased the stability of the printerhead while moving on the rack gears. image ‘3rd solution

Image 3rd solution:

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_3.1.jpg)
					
Printer SW:

In coding part we were able to measure accurately the distance between grabbing and placing the brick on the printing plate and able to work to place couple of bricks for demo .
The below pictures show how the bricks are placed by printhead with successful test run.
![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_3.2.jpg)

**Conveyer and Storage team**

we made a prototype for the conveyor assembly which carries the printing plate from printing assembly and delivers it to storage warehouse for customer delivery.
The prototype has a mechanism to stack the finished plate on the storage with a forklift assembly.
below picture shows the prototype with the forklift type assembly

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/conveyor_1.1.jpg)
Forklift assembly to drop printed plates to storage is below.
![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/conveyor_1.2.jpg)

### Fourth iteration: 8th of Jan, 2016

Tasks : To calibrate the motor to know starting point in both printer and conveyor.
            To make printer assembly including the bridge carrying the printer stronger.
            Brick supply warehouse building initial prototype.
            Plate supply warehouse building initial prototype.


Printer HW:
Here we have added pressure sensor at the starting point where motor starts its journey to pick up the brick from brick warehouse. This sensor is connected to the NXT and it counts how many steps it has covered and what position the printer is currently.The below image shows the sensor at start.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_4.2.jpeg)

Next in printer assembly. The handle which picks the brick has to be calibrated to start from initial point every time. So we have installed a pressure sensor there to let the handle know it reaches the starting point and can go back down to pick brick or place brick . The below image shows the sensor at the start position.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_4.1.jpeg)

Printer SW:

In coding part we were able to measure accurately the distance between grabbing and placing the brick on the printing plate and able to work to place couple of bricks for demo .

Conveyor HW:

The Conveyor assembly also needs to be accurately calibrated to its starting point. Here we install a pressure sensor to the assembly and check when it touches the end point while travelling back and forth and when it gets plate from plate ware house. The below image shows the conveyor sensor.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/conveyor_4.1.jpeg)

Printer assembly bridge:

Here we had noticed that stability of the printer assembly bridge needed to be stronger when the calibrated accuracy should work properly , So we made the structure more stable . The below image shows the improved version.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/printer_4.3.jpeg)

Brick Supply warehouse:

We have done the initial prototype of brick warehouse. Simple gravity based model which has smooth surface to load the bricks from top and go down by a curved surface to the landing area. Below images show the initial prototype for the design .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/brick_supply_1.1.jpeg)

Support structure for warehouse

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/brick_supply_1.2.jpeg)

Plate supply warehouse iteration:

we have done a initial prototype for plate warehouse assembly consisting of NXT with motors to fetch plates out of plate ware house. Still we need to make improvements on this . Below image shows the first iteration.


![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/plate_bridge_1.1.jpeg)


### Fifth iteration: 15th of Jan, 2016

Tasks : To improve stability of brick warehouse and extend its functionality to be able to print more plate.
        To improve stability of conveyor 
        To improve plate ware house.

Brick Supply warehouse:

We have improved the initial brick supply which uses gravity to get bricks down. we need the bricks to be supplied so that we can print more plate at a time. currently we improved it to hold more bricks and also we are working on refilling systems as soon as the bricks are getting emptied we can fill them up .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/brickwareHouse_2.1.jpeg)

Conveyor HW:

Conveyor had instability and accuracy was getting affected . we stabilized by altering the design of this model and also we discussed new technique t load plate on to the conveyor system . which will be explained in next plate supply section . below image shows the new structure for conveyor.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/conveyor_5.1.jpeg)


Plate supply warehouse iteration 2:

We discussed on supplying plates in new method . earlier we were thinking of picking up the plate from warehouse and placing on top of conveyor . But this was not working out properly as expected since while picking up the plate we were having difficulty when we have the bar code attached to plates for virtual reality reading .
So we came up with new design where plates are slide from warehouse which will be on top of the conveyor when conveyor is positioned . While conveyor comes to place the plate drops from the warehouse and fits. which eliminates the trouble we were having.

Below two images shows the new design for warehouse .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/PlateSupply_1.1.jpeg)

Closeup look into the warehouse

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/PlateSupply_1.2.jpeg)




 