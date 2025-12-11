# AntiTheftSystem

This project implements a vehicle anti‑theft detection system running on a single Arduino Mega board.
The system relies on an ultrasonic sensor (or multiple sensors) to detect unauthorized movement inside the vehicle cabin.

When the driver exits the vehicle, they enable the system.
From this moment on, the device continuously monitors motion using ultrasonic distance readings.
If suspicious movement is detected (e.g., a person entering or reaching into the vehicle), the system triggers an alarm output.

System Description

The device is powered by the vehicle's 12V line (regulated down for the Arduino Mega).
When armed, the microcontroller continuously polls ultrasonic sensor data and performs threat analysis.
If movement is detected:

The system uses FreeRTOS to create multiple deterministic tasks running concurrently.

Task A: Sensor Polling Task
Priority: High
Period: every 20–50 ms
Reads ultrasonic sensor distance.
Performs data filtering (moving average, outlier rejection).
Pushes distance measurements to a thread-safe queue.

Task B: Threat Analysis Task
Priority: Medium
Period: every 100 ms
Reads filtered distance values from queue.
Implements movement-detection logic:
Compare current distance with baseline distance recorded at arming time.
Detect rapid changes or progressive distance decrease.
Maintain a “suspicion score” over time.
If threat detected, signals the Alarm Task using a FreeRTOS event group.

Task C – Alarm Handler Task
Priority: Medium–High
Reacts to events from Threat Analysis
Activates buzzer/LED
Must implement a non-blocking blinking/beeping pattern using FreeRTOS delays.
