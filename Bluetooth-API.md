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
NXTs use `sendMessageWithParam` function to send messages and read from `messageParams` array. Each parameter is 2-byte and in form of integers.

Detailed documentation of Bluetooth Functions [here](http://help.robotc.net/WebHelpArduino/scr/NXT_Functions_New/NXT_Functions_Bluetooth.htm).

## NXT <-> PC
Explanation will be added later.

NXT's Bluetooth Protocol:
https://github.com/CSCWLab2015/nxt/blob/master/wiki/Appendix_2-LEGO_MINDSTORMS_NXT_Direct_commands.pdf
```
Raw message e.g.: 15 0 128 9 0 11 1 2 3 4 5 6 7 8 9 10 11
raw[0:2]: Bluetooth header: Length
raw[2]: Requires reply 0x00 or not 0x80
raw[3]: Message type. Code is 0x09 for text messages
raw[4]: Mailbox number 0x00-0x09 / Error > 0x00 [Appendix_2 pg.12]
```

![](https://cloud.githubusercontent.com/assets/12039450/12354096/edfc5890-bb93-11e5-8af6-9ccf03f24367.png)
![](https://cloud.githubusercontent.com/assets/12039450/12354098/f1326054-bb93-11e5-8f51-b823f5c9f447.png)