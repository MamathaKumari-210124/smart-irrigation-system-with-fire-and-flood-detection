# Smart Irrigation System with Fire and Flood Detection

## Overview

The Smart Irrigation System with Fire and Flood Detection is an Arduino-based project designed to improve agricultural efficiency and safety. The system automatically controls irrigation based on soil moisture levels while continuously monitoring fire and flood conditions. Priority-based logic ensures that emergency situations such as fire and flooding override irrigation operations to prevent damage and resource wastage.

## Objectives

* Automate irrigation using soil moisture sensing.
* Detect fire and provide immediate alerts.
* Detect flood conditions and prevent over-irrigation.
* Implement priority-based control logic.
* Display real-time system status using an LCD.

## Features

* Automatic irrigation control
* Soil moisture monitoring
* Fire detection and alert system
* Flood detection and alert system
* Priority-based decision making
* Real-time LCD status display
* Low-cost and efficient implementation

## Components Used

### Hardware Components

* Arduino Uno
* Soil Moisture Sensor
* Water Level Sensor
* Flame Sensor
* Relay Module
* Water Pump
* Buzzer
* 16x2 I2C LCD Display

### Software Tools

* Arduino IDE
* Tinkercad

## Working Principle

The system continuously reads data from the soil moisture sensor, water level sensor, and flame sensor.

* If the soil is dry, the pump automatically turns ON.
* If the soil is wet, the pump turns OFF.
* If fire is detected, the system immediately stops irrigation and activates an alert.
* If flood conditions are detected, irrigation is stopped to prevent water wastage.

### Priority Logic

Fire > Flood > Irrigation

This ensures that safety-related events always take precedence over irrigation operations.

## Output Scenarios

### Soil Dry

* Pump ON
* LCD displays: "Soil: DRY"

### Soil Wet

* Pump OFF
* LCD displays: "Soil: WET"

### Fire Detected

* Pump OFF
* Buzzer ON
* LCD displays: "FIRE ALERT!"

### Flood Detected

* Pump OFF
* Buzzer ON
* LCD displays: "FLOOD ALERT!"

## Applications

* Smart Agriculture
* Automated Irrigation Systems
* Fire Safety Monitoring
* Flood Prevention Systems
* Precision Farming

## Advantages

* Saves water
* Improves agricultural safety
* Cost-effective solution
* Easy to implement
* Real-time monitoring and alerts

## Future Scope

* IoT integration using MQTT and Wi-Fi
* Mobile application notifications
* Cloud-based monitoring
* AI-based prediction systems
* Remote farm management

## Author

**Mamatha Kumari**

B.Tech - Electronics and Communication Engineering
BVRIT HYDERABAD College of Engineering for Women
