What is the network topology/iot protocols used? what protocols and how? What sort of data rate. Message protocol diagram.

BLE will be used for wireless communication between sensor nodes and base node. The proposed packet structure is below, the size of the payload has been decided but the memory layout of the payload/sensor information is still to be determined.
```
Packet: {
    magic number: u8,
    payload_type: u8,
    payload: 32 bytes
}
```

<img width="882" alt="Screenshot 2025-05-15 at 14 30 18" src="https://github.com/user-attachments/assets/5c626014-7e24-4bf9-84bf-ed2941b170b5" />