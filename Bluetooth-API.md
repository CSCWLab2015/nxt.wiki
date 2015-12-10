The communication medium of all NXT-based machines in the prototype is Bluetooth. Each machine is able to receive and/or send messages in a specific format in Hexadecimal.

## Message Format
Each message sent to and received from a machine has a header and some payload.

### Header
Contains meta information about the payload. Each entity in the header must be exactly 2 Hexadecimal digits. Leading zero must not be omitted (e.g. `0A` is valid, `A` is invalid). Finally, the length of massage must not exceed 58 bytes (116 Digits). 
Below are the entities required (in-order) in the header:
* `<messageLength>`: Total length of the message. Incl. header and payload.
* `<senderID>`: ID of the sender
* `<receiverID>`: ID of the designated receiver
* `<messageType>`: Type of message (request/reply)
* `<method>`: Operation related to this message

### Payload
Contains data or error codes. The length of payload should not exceed 48 hex digits.
* `<data>`

**A complete message will have the following format:**

`<messageLength> <senderID> <receiverID> <messageType> <method> <data>`

Example: `0F B1 A2 A0 B0 1FFFFFF`

## Specification
### The NXT-based machines
* Plates
* Bricks
* Conveyor
* Printer
* Delivery

### Message types
* Request
* Reply

### Methods

Methods are machine specific.
* Plates
 * `Status`: Inventory information
 * `Load`: Load plate to the conveyor. `Payload`: Item#
* Bricks
 * `Status`: Inventory information
* Conveyor
 * `Status`: Current status
 * `Transport`: Movement of plates to another location. `Payload`: Item#, Destination
 * `Move`:  Take-over function for printer. `Payload`: Distance
* Printer
 * `Status`: Status of the printer
 * `Print`: Print on a plate. `Payload`: Item#, Letter in the specific [representation system](https://github.com/CSCWLab2015/NXT/wiki/Letter-Representation-System).
 * `Progress`: Progress of the printing
* Delivery
 * `Status`: Inventory information