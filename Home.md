Long Title: **Smart Room Monitoring and Occupancy Estimation System with Data Fusion**

Short Title (Rainbow Code): **Deimos-Pink**

# Team Members
- McArthur Alford (46967307)
    - Thingy52 - humidity, temp, gas sensors
    - MMWave / Bluetooth device scanning for room occupancy
- Emma Thomas (46968322)
    - Base node - receives sensor data and makes sense of it
    - Display/interactive node - alerts displayed, can dismiss buzzer alert
- Thomas Paull (46969084)
    - Disco board - audio levels, magnetic field levels
    - Web Dashboard

# Description:
Deimos-Pink is a smart environmental monitoring and occupancy estimation system designed for shared indoor spaces such as classrooms, labs, or study rooms. The system integrates multiple sensors (temperature, humidity, light, gas/CO₂, motion) and passive device detection (via Bluetooth scanning) to estimate room occupancy and environmental comfort. By fusing data from these multiple sources, the system aims to produce a more accurate understanding of room conditions and usage patterns. The system provides real-time alerts using a buzzer when certain thresholds (e.g., high CO₂ levels or overcrowding) are met. A central web dashboard displays live and historical data, including estimated people count, environmental metrics, and alert logs, to assist users or facilities staff in maintaining a healthy and productive room environment.

The system consists of multiple embedded sensor nodes communicating over Bluetooth to a central base node, which aggregates and processes the data before forwarding it to the web dashboard via Wi-Fi.

# Deliverables and Key Performance Indicators (KPIs)
1.	Sensor Node 
	- A fully functional embedded node that reliably collects temperature, humidity, light, CO₂/gas, and motion data.
	- Sensor readings are logged at consistent intervals (e.g. every 10s), with <5% missing/error rate over 1-hour runtime.
2.	Occupancy Estimation via Data Fusion
	- Accurate real-time estimation of room occupancy using motion detection and Bluetooth-based phone detection.
	- KPI: System can estimate number of occupants within ±1 person margin for up to 5 people in controlled test environment.
3.	Alert System with Buzzer
	- Configurable thresholds (e.g., CO₂ > 1000 ppm, estimated occupancy > 5) trigger buzzer alerts on base node.
	- KPI: Alerts are generated within 2 seconds of threshold violation and silenced within 2 seconds of resolution.
4.	Wireless Communication Between Nodes
	- Bluetooth-based communication between sensor nodes and the base node with <1s latency.
	- KPI: >95% successful data delivery rate in a multi-node network within a 4x4m room.
5.	Web Dashboard with Real-Time & Historical Data
	- A responsive and readable dashboard that displays environmental stats, estimated occupancy, and alert history.
	- KPI: Data is updated in real-time (<3s delay) and graphs display at least 15 minutes of historical data.

# DIKW Pyramid
![dikw pyramid](https://github.com/user-attachments/assets/822b0995-ef4b-40f4-aef6-d9ca990a8bb8)

<img width="882" alt="Screenshot 2025-05-15 at 14 30 18" src="https://github.com/user-attachments/assets/5c626014-7e24-4bf9-84bf-ed2941b170b5" />
