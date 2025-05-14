# Hardware Architecture
## Sensor Integration
The following sensors are utilized as part of this project:
- Air Quality/CO2 S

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