**=== TO BE CHANGED ===**

The inter-communication between NXT-based modules is done via Bluetooth. Each module is able to receive and/or send messages. These messages are expected to be in JSON with specific representations. The JSON object should be serialized into string and passed to the destination module. In case of errors, the reply message will hold an error message in the `"error"` field.

**The NXT-based modules are:**
* Plate Inventory
* Brick Inventory
* Conveyor
* Brick Assembler
* Delivery


# Plate Inventory
## Stock
### Request
```json
{
"type":"request",
"method":"stock"
}
```
### Reply
```json
{
"type":"reply",
"method":"stock",
"stock":120,
"error":""
}
```


# Brick Assembler
## Print
### Request
```json
{
"type":"request",
"method":"print",
"itemid":101,
"data":"0010001010100011111110001"
}
```
The value of `"data"` should follow the [Letter Representation System](https://github.com/CSCWLab2015/NXT/wiki/Letter-Representation-System).
### Reply
```json
{
"type":"reply",
"method":"print",
"itemid":101,
"error":""
}
```

## Progress 
### Request
```json
{
"type":"request",
"method":"progress",
"itemid":101
}
```
### Reply
```json
{
"type":"reply",
"method":"progress",
"itemid":101,
"progress":"85%",
"time":"1449173628",
"error":""
}
```