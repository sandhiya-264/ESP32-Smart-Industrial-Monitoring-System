# ESP32-Based Smart Industrial Monitoring System
## Project Screenshots

### Normal Operating Condition
![Normal Output](normal.png)

### High Temperature Alert
![High Temperature Alert](high temp.png)

### Serial Monitor Output
![Serial Monitor](serialmonitor.png)

## Simulation Platform
[View Wokwi Simulation](https://wokwi.com/projects/482303527000089601)


## Project Overview
This project implements a smart industrial monitoring system using the ESP32 microcontroller. It monitors temperature and humidity using a DHT22 sensor and displays real-time readings on an OLED display.

When the temperature reaches or exceeds 35°C, the system activates a buzzer to indicate a high-temperature warning.

The project is developed and tested using Wokwi simulation.

## Objectives
- Monitor temperature and humidity in real time.
- Display sensor readings using an OLED display.
- Detect abnormal temperature conditions.
- Generate an alert using a buzzer.
- Understand embedded systems and sensor interfacing.

## Components Used
 ESP32 - Microcontroller 
 DHT22 -Temperature and humidity sensing 
 SSD1306 OLED - Display 
 Buzzer - Alert indication 

## Software and Tools
- Wokwi Simulator
- Embedded C/C++
- Arduino Framework

## Pin Configuration

| Component | ESP32 Pin |
|---|---|
| DHT22 DATA | GPIO 15 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| Buzzer Positive | GPIO 25 |
| Components VCC | 3.3V |
| Components GND | GND |

## Working Principle
1. ESP32 initializes the DHT22 sensor and OLED display.
2. The DHT22 measures temperature and humidity.
3. ESP32 reads sensor values every 2 seconds.
4. The readings are displayed on the OLED screen and Serial Monitor.
5. If temperature is 35°C or above, the buzzer activates.
6. When temperature is below 35°C, the buzzer remains OFF.

## Alert Condition
- Temperature below 35°C: Normal Condition.
- Temperature equal to or above 35°C: High Temperature Warning.

## Simulation Results
The system was tested using Wokwi simulation.

- Normal Condition: 24°C, 40% humidity.
- High Temperature Condition: 38°C.
- Buzzer activation verified during high-temperature condition.

## Skills Demonstrated
- Embedded C/C++ Programming
- ESP32 Microcontroller
- Sensor Interfacing
- GPIO Programming
- I2C Communication
- Conditional Logic
- Hardware Simulation

## Future Improvements
- Add additional industrial sensors.
- Implement wireless monitoring using Wi-Fi.
- Store sensor readings in a cloud database.
- Develop a remote monitoring dashboard.

## Author
Developed as an Embedded Systems learning project.
