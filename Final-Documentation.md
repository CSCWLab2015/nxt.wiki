# Final product documentation

## Printer and Brick warehouse assembly

Our final assembly for printer and warehouse ha several sensors namely color and pressure sensors to check for error and to calibrate the printer head properly every time it starts printing. We have made the structure stable by adding additional bricks to structure. Below picture shows the overall assembly of printer .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/Printer_final_1.1.jpeg)

Calibration was main issue for our printer head, Every time we had to check if the head is having proper distance to pick up the brick and place on top of plate . So for this issue we used a pressure sensor attached to printer head , which moves up and down and can calibrate the initial point and for each movement a error is added up . But with pressure sensor we avoid this error accumulating and creating error while picking up brick or placing on top of plate. Below picture shows the sensor used for printer head .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/Printer_final_1.2.jpeg)

Second calibration issue was with horizontal movement of printer head on the bridge of printer . Here also the error was getting added up each time the test was performed for horizontal movement of printer , So we again added pressure sensor to set the initial point for printer when it starts movement . we count the rotation of wheel get the number of steps it moved and calibrate the pressure sensor to detect the initial position of the horizontal movement of printer. Below image shows the sensor .

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/Printer_final_1.3.jpeg)

Next we have brick ware house which stores bricks and it uses gravity to push down bricks one by one to the loading area where printer head picks up the bricks one by one. This gravity based system is reliable and can be extended to store more bricks to print more than two plates. Below image shows the warehouse.

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/BrickWH_final_1.1.jpeg)

We use two color sensors attached to printer head and ware house to check for error occurring during print operation. When brick is available the printer head picks up brick and color sensor checks the red brick and confirms that its available and picked up by printer head , Next printer head prints the brick on the plate and the color sensor attached to printer head checks if the brick is printed . If not printed the operation of printing takes place again and sensor checks when printed properly the operation is completed.


![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/Printer_final_1.5.jpeg)
  



## Conveyor and Plate warehouse assembly

Our vision of the Industry 4.0 revolution is for “cyber-physical” production line where sensor-laden “smart nxt” tell machines how they should be processed. Smart, embedded nxts can then start working seamlessly together by the server. This process will be capable of self-governance across a decentralized, modular system. Rigid, centralized factory control systems will ultimately give way to decentralized intelligence as nxt-to-nxt communication hits the floor.

In the production line, the work pieces contain information in the form of production parameters, and the parts know what they are and can communicate with the facility through server. Seamless integration of these systems eliminates the need for line controllers. Firstly the loading motor pushes up to provide one plate from plate-warehouse as instructed by the server. The motor then goes back to the starting point, where a touch sensor applies here to make sure the motor comes back to the right position precisely.

Once the goal has achieved, the server would instruct the forklift to move down to fix the plate on conveyor exactly, and then the sonar sensor would immediately update the rest of the system that the inventory had been successfully moved by measure the depth of plate warehouse. After that the forklift would go back to its initial position accurately, with the checking of another touch sensor too.

After fixing the plate on the conveyor, another motor would control the conveyor to move forward, while the plate will soon go through a color sensor for scanning. A unique barcode is provided for every plate in the production line. This tag identifies the work piece at each state, and ensures proper information forwarding. If the color sensor detects a mistake in the plate, the server would immediately arrange another one from warehouse. 

After approaching the printer correctly, the plate would request to be processed with the appropriate method by server, and the conveyor will push backwards with another touch sensor assuring it in the right start position. From the moment that the letter is permanently written onto the plate, the work piece knows what it is. 

Images coming soon...
