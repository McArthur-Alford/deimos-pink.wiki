# Hardware Architecture
## Sensor Integration
The following sensors may utilized as part of this project (still being narrowed down to 5):
- temperature - Comfort measure 
- mmwave - Comfort measure (room occupancy)
- humidity - Comfort measure
- audio - Comfort measure (noisy)
- light - Comfort measure (brightness)
- CO₂/gas - Comfort measure (air quality)
- motion - Comfort measure (room activity/occupancy)
- magnetometer - magneticness of the room
- luck - Comfort measure (how lucky is this room)

As each sensors data output has its own memory layout, a struct representation is constructed for each sensor.
These structs are wrapped in a tagged union to combine them into a single type.
Each sensor is required to have a `poll_sensorname()` function which polls the sensor in a non-blocking way and returns an instance of this tagged union.

Sensor polling is configured by storing function pointers to polling methods in an array. A task is initialized to poll each of these functions, passing the data along to the transmitter task which transmits the tagged union via bluetooth.

This approach allows for code which is easily configurable, well organized, and easily deployable to multiple sensor devices without rewriting code (which is likely to be necessary).

### Hardware
- Thingy52 - temperature, humidity, CO₂/gas (luck also)
- nrf52840dk (with mmwave) - bluetooth scanning, mmwave (room occupancy estimation)
- nrf52840dk - base node (communication with PC)
- Disco L475 IOT01 - microphone (audio levels), magnetometer

## Block Diagram
```mermaid
flowchart TB
  subgraph Sensor_Node["Sensor Node"]
    direction TB
    Temp[Temperature<br/>Sensor]
    Hum[Humidity<br/>Sensor]
    Light[Light<br/>Sensor]
    Gas[CO₂/Gas<br/>Sensor]
    Motion[Motion<br/>Sensor]
    BT[Bluetooth<br/>Scanner]
    SN[Aggregator Task]
    SNBT[Transmitter Task]
    Temp --> SN
    Hum --> SN
    Light --> SN
    Gas --> SN
    Motion --> SN
    BT --> SN
    SN -->|Queue| SNBT
  end

  subgraph Host_Node["Host Node"]
    direction TB
    SNBT -->|Bluetooth| HN
    HN[Host Node]
    Fusion[Data Fusion<br/>Module]
    Alert[Buzzer<br/>Alert System]
    UART[UART<br/>Interface]
    HN --> Fusion
    Fusion --> Alert
    Fusion --> UART
  end

  UART -->|UART| PC["PC Dashboard"]
```

## Flowchart
### Sensor Node Flowchart
```mermaid
flowchart LR
    subgraph Aggregator_Task["Aggregator Task"]
      direction TB
      Start1(("Start"))
      Loop1{"while true"}
      Start1 --> Loop1
      Loop1 --> PollSensors["Poll sensors (Temp, Hum, Light, CO₂, Motion, BT)"]
      PollSensors --> HasUpdate{"Update available?"}
      HasUpdate -- yes --> Enqueue[[Push update to queue]]
      Enqueue --> Loop1
      HasUpdate -- no --> Loop1
    end

    subgraph Transmitter_Task["Transmitter Task"]
      direction TB
      Start2(("Start"))
      Loop2{"while true"}
      Start2 --> Loop2
      Loop2 --> Dequeue[[Wait for and pop queue item]]
      Dequeue --> Transmit["BT transmit item"]
      Transmit --> Loop2
    end
```