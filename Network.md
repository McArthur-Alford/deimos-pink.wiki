What is the network topology/iot protocols used? what protocols and how? What sort of data rate. Message protocol diagram.

BLE will be used to communicate between sensor nodes and base node. 
```
Packet: {
    magic number: u8,
    payload_type: u8,
    payload: 32 bytes
}
```