The communication medium of all NXT-based machines in the prototype is Bluetooth. Each device is able to send/receive messages to/from other NXTs or any other Bluetooth enabled devices as long as they support the [Serial Port Profile](https://developer.bluetooth.org/TechnologyOverview/Pages/SPP.aspx) protocol.

RobotC provides a number of [methods](http://help.robotc.net/WebHelpArduino/scr/NXT_Functions_New/NXT_Functions_Bluetooth.htm) to assist Bluetooth communication. The SDK provides methods for passing raw Hex messages and methods for parametrized messages. Raw messages can be as large as 58 bytes. In this work we use the simpler parametrized messages, packing 6 bytes in each message. Read more about RobotC's Bluetooth API [here](http://help.robotc.net/WebHelpArduino/index.htm#page=NXT_Functions_New/Setting_up_Bluetooth_for_NXT.htm).

In order to realize communication between NXTs and other devices, we defined specifications for the message format.
## Conventions
Each message consists of three chunks (params). Each chunk is 2 bytes, 4 hex digits, or an integer ranging -32767 to +32767.

1. Receiver
2. Method
3. Payload (optional)

Receiver is the ID of designated device. Method is the code specifying the title of the message. Payload is the data.

## NXT <-> NXT
*Send*  
Send messages using RobotC's `sendMessageWithParam` function.

*Receive*  
Read from `messageParams` array followed by a call to `ClearMessage` function.

Detailed documentation of Bluetooth Functions is available [here](http://help.robotc.net/WebHelpArduino/scr/NXT_Functions_New/NXT_Functions_Bluetooth.htm).

## NXT <-> PC
From NXT side, the messages are send and received similar to how it's done between NXTs (NXT <-> NXT).

Messages send and received from a PC are in raw hexadecimal digits. Each message has a header, indicating meta data about the message itself. Refer to [Appendix_2-LEGO_MINDSTORMS_NXT_Direct_commands.pdf](https://github.com/CSCWLab2015/nxt/blob/master/wiki/Appendix_2-LEGO_MINDSTORMS_NXT_Direct_commands.pdf) for detailed documentation of header format and codes. 

A message sent to NXT that requires an acknowledgment reply looks like
```
Hex: 0F 00 80 09 00 0B 01 02 03 04 05 06 09 0A 0B 
Dec: 15 0 128 9 0 11 1 2 3 4 5 6 7 8 9 10 11

Explanation:
message[0:2]: Bluetooth header: Length
message[2]: Requires reply 0x80 (0x00 if it doesn't)
message[3]: Message type. Code is 0x09 for text messages
message[4]: Mailbox number 0x00-0x09 / Error > 0x00 [Appendix_2 pg.12]
message[5]: Length of payload
message[5:15]: Payload
```