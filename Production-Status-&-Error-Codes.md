This document shows all notification messages that will be sent during production, for example: error messages, printing progress and printing status. 

## Status Codes
*Notifications about the status of the plate throughout the production lifecycle.*
* `800`: Job Submitted
* `801`: Job Started
* `802`: Job Done
* `810`: Printing*
* `820`: Moving to printer
* `821`: Moving to delivery warehouse
* `830`: Loading
* `831`: Unloading

*Accompanies by payload data.

## Error Codes
*Errors occurred throughout the production lifecycle.*
* `900`: Bluetooth communication error
* `901`: Job could not be started
* `910`: Brick is not available in the ware house to be used in printing
* `911`: Brick is not picked up by the printer head from the bricks warehouse
* `912`: Brick is not unloaded from the printer head.
* `913`: Brick is not in the correct location on the plate.
