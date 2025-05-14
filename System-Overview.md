# Hardware Architecture
## Block Diagram
```mermaid
flowchart LR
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
## Sensors/HW Requirements