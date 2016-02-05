This document shows all notification messages that will be sent during production, for example: error messages, printing progress and printing status. 

## `8xx` Status Codes
*Notifications about the status of the plate throughout the production lifecycle.*
* `801`: Job Submitted
* `802`: Job Started
* `803`: Job Done
* `810`: Printing*
* `820`: Moving to printer
* `821`: Moving to delivery warehouse
* `830`: Loading
* `831`: Unloading
* `832`: Plate's Barcode*

*Accompanies by payload data.

## `9xx` Error Codes 
*Errors occurred throughout the production lifecycle.*
* `901`: Bluetooth communication error
* `902`: Job could not be started
* `910`: Brick is not available in the ware house to be used in printing*
* `911`: Brick is not picked up by the printer head from the bricks warehouse
* `912`: Brick is not plugged to the plate (still in the head)*
* `913`: Brick is not plugged to the correct position on the plate*
* `930`: No plates in the warehouse*

*Errors that require human intervention.
