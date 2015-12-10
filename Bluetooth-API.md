**=== Work In Progress ===**

The communication medium of all NXT-based machines in the prototype is Bluetooth. Each machine is able to receive and/or send messages in a specific format in Hexadecimal.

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


**The NXT-based machines**
* Plate Inventory
* Brick Inventory
* Conveyor
* Printer
* Delivery

**Message types**
* Request
* Reply

**Methods**
Methods are machine specific.
* Plates
 * Status
 * Load
* Bricks
 * Status
* Conveyor
 * Status
 * Move
* Printer
 * Status
 * Print *[Message payload should follow the [Letter Representation System](https://github.com/CSCWLab2015/NXT/wiki/Letter-Representation-System).]*
 * Progress
* Delivery
 * Status