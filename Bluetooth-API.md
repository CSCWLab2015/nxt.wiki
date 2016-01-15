The communication medium of all NXT-based machines in the prototype is Bluetooth. Each machine is able to send and/or receive messages in a specific format in Hexadecimal.

## Message Format
Each message sent to and received from a machine is consist of a header and some payload.

### Header
Contains meta-information about the message and the payload. Each entity in the header must be exactly 2 Hexadecimal digits. Leading zero must not be omitted (e.g. `0A` is valid, `A` is invalid). Finally, the length of a header should be exactly 10 hex digits.
Below are the entities required (in-order) in the header:
* `<messageLength>`: Total length of the message. Including header and payload, the total length of a message should not exceed 58 bytes (116 Digits).
* `<senderID>`: ID of the sender
* `<receiverID>`: ID of the designated receiver
* `<messageType>`: Type of message (request/reply)
* `<method>`: Operation related to this message (print/status)

### Payload
Contains data or error codes. The length of payload should not exceed 48 hex digits.
* `<data>`

**A complete message is supposed to have the following format:**

`<messageLength> <senderID> <receiverID> <messageType> <method> <data>`

Example: `1F A2 A0 A0 B0 1F8721F` means the length of a message is 1F, senderID is A2 (printer), receiverID is A0 (plate), message type is A0(request), method is B0 (print) and data is 1F8721F (letter E)

## Specification
### The NXT-based machines
* Plates (A0)
* Bricks (A1)
* Conveyor (A2)
* Printer (A3)
* Delivery (A4)

### Message types
* Request (A0)
* Reply (A1)

### Methods
Methods are specific in different machines.
* Plates
  * `Status (B1)`: Inventory information
  * `Load`: Load plate to the conveyor. 
  * (`Payload`: Item numbers)  	
* Bricks
  * `Status (B1)`: Inventory information
* Conveyor
  * `Status (B1)`: Current status
  * `Transport`: Movement of plates to another location. 
  * (`Payload`: Item numbers, Destination)
  * `Move`:  Take-over function for printer. `Payload`: Distance
* Printer
  * `Status (B1)`: Status of the printer
  * `Print (B0)`: Print on a plate. 
  * (`Payload`: Item numbers, Letter in the specific [representation system](https://github.com/CSCWLab2015/NXT/wiki/Letter-Representation-System).)
  * `Progress`: Progress of the printing
* Delivery
  * `Status (B1)`: Inventory information

![](https://cloud.githubusercontent.com/assets/12039450/12354090/db95c862-bb93-11e5-968a-ab05c6aa6b18.png)

![](https://cloud.githubusercontent.com/assets/12039450/12354096/edfc5890-bb93-11e5-8af6-9ccf03f24367.png)

![](https://cloud.githubusercontent.com/assets/12039450/12354098/f1326054-bb93-11e5-8f51-b823f5c9f447.png)