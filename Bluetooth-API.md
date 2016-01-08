The communication medium of all NXT-based machines in the prototype is Bluetooth. Each machine is able to send and/or receive messages in a specific format in Hexadecimal.

## Message Format
Each message sent to and received from a machine is consist of a header and some payload.

### Header
Contains meta-information about the message and the payload. Each entity in the header must be exactly 2 Hexadecimal digits. Leading zero must not be omitted (e.g. `0A` is valid, `A` is invalid). Finally, the length of a header should not exceed 10 hex digits.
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