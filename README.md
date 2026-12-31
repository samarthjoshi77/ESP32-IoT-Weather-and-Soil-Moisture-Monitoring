
# ESP32 IoT-Based Weather and Soil Moisture Monitoring System

## Project Overview

This project is an IoT-based monitoring system developed using ESP32, DHT11 temperature and humidity sensor, soil moisture sensor and Blynk IoT platform.

The system measures environmental temperature, humidity and soil moisture and displays the sensor readings remotely on a mobile or web dashboard using Wi-Fi connectivity.

## Components Required

- ESP32 Development Board
- DHT11 Temperature and Humidity Sensor
- Soil Moisture Sensor
- Breadboard
- Jumper Wires
- USB Cable
- Wi-Fi Connection

## Software and Technologies

- Arduino IDE
- ESP32 Board Package
- Blynk IoT Platform
- C/C++ Programming
- Wi-Fi Communication

## Circuit Connections

| Component | ESP32 Pin |
|---|---|
| DHT11 VCC | 3.3V |
| DHT11 GND | GND |
| DHT11 DATA | GPIO 15 |
| Soil Sensor VCC | 3.3V |
| Soil Sensor GND | GND |
| Soil Sensor AO | GPIO 34 |

Check your sensor module's voltage requirements.
Never apply more than the safe ESP32 ADC input voltage to GPIO 34.

## Blynk Virtual Pins

| Virtual Pin | Parameter | Unit |
|---|---|---|
| V0 | Temperature | °C |
| V1 | Humidity | % |
| V2 | Soil Moisture | % |

## Working Principle

1. DHT11 measures temperature and humidity.
2. Soil moisture sensor measures the relative moisture condition of the soil.
3. ESP32 collects sensor readings.
4. ESP32 processes the readings.
5. Data is transmitted to Blynk IoT through Wi-Fi.
6. Sensor readings are displayed on the Blynk dashboard.

## Installation

1. Install Arduino IDE.
2. Install ESP32 board support.
3. Install the following libraries:
   - Blynk
   - DHT sensor library
4. Open `ESP32_Weather_Monitor.ino`.
5. Enter your Wi-Fi and Blynk credentials.
6. Select the correct ESP32 board and COM port.
7. Upload the program.
8. Open Serial Monitor at 115200 baud.
9. Check the Blynk dashboard.

## Soil Moisture Calibration

The initial calibration values used in this project are:

- Dry value: 3500
- Wet value: 1900

These values must be calibrated according to the actual sensor and soil conditions.

The displayed soil moisture is an approximate calibrated percentage.

## Features

- Real-time temperature monitoring
- Real-time humidity monitoring
- Soil moisture monitoring
- Wireless data transmission
- Remote monitoring through Blynk IoT
- Low-cost IoT implementation

## Applications

- Smart agriculture
- Greenhouse monitoring
- Home gardening
- Plant monitoring
- IoT educational projects

## Future Scope

- Automatic irrigation system
- Water pump control
- Mobile notifications
- Cloud data logging
- Advanced environmental sensors
- Solar-powered monitoring

## Author

Samarth

## License

This project is available under the MIT License.
# ESP32 IoT-Based Weather and Soil Moisture Monitoring System

## Project Overview

This project is an IoT-based monitoring system developed using ESP32, DHT11 temperature and humidity sensor, soil moisture sensor and Blynk IoT platform.

The system measures environmental temperature, humidity and soil moisture and displays the sensor readings remotely on a mobile or web dashboard using Wi-Fi connectivity.

## Components Required

- ESP32 Development Board
- DHT11 Temperature and Humidity Sensor
- Soil Moisture Sensor
- Breadboard
- Jumper Wires
- USB Cable
- Wi-Fi Connection

## Software and Technologies

- Arduino IDE
- ESP32 Board Package
- Blynk IoT Platform
- C/C++ Programming
- Wi-Fi Communication

## Circuit Connections

| Component | ESP32 Pin |
|---|---|
| DHT11 VCC | 3.3V |
| DHT11 GND | GND |
| DHT11 DATA | GPIO 15 |
| Soil Sensor VCC | 3.3V |
| Soil Sensor GND | GND |
| Soil Sensor AO | GPIO 34 |

Check your sensor module's voltage requirements.
Never apply more than the safe ESP32 ADC input voltage to GPIO 34.

## Blynk Virtual Pins

| Virtual Pin | Parameter | Unit |
|---|---|---|
| V0 | Temperature | °C |
| V1 | Humidity | % |
| V2 | Soil Moisture | % |

## Working Principle

1. DHT11 measures temperature and humidity.
2. Soil moisture sensor measures the relative moisture condition of the soil.
3. ESP32 collects sensor readings.
4. ESP32 processes the readings.
5. Data is transmitted to Blynk IoT through Wi-Fi.
6. Sensor readings are displayed on the Blynk dashboard.

## Installation

1. Install Arduino IDE.
2. Install ESP32 board support.
3. Install the following libraries:
   - Blynk
   - DHT sensor library
4. Open `ESP32_Weather_Monitor.ino`.
5. Enter your Wi-Fi and Blynk credentials.
6. Select the correct ESP32 board and COM port.
7. Upload the program.
8. Open Serial Monitor at 115200 baud.
9. Check the Blynk dashboard.

## Soil Moisture Calibration

The initial calibration values used in this project are:

- Dry value: 3500
- Wet value: 1900

These values must be calibrated according to the actual sensor and soil conditions.

The displayed soil moisture is an approximate calibrated percentage.

## Features

- Real-time temperature monitoring
- Real-time humidity monitoring
- Soil moisture monitoring
- Wireless data transmission
- Remote monitoring through Blynk IoT
- Low-cost IoT implementation

## Applications

- Smart agriculture
- Greenhouse monitoring
- Home gardening
- Plant monitoring
- IoT educational projects

## Future Scope

- Automatic irrigation system
- Water pump control
- Mobile notifications
- Cloud data logging
- Advanced environmental sensors
- Solar-powered monitoring

## Author

Samarth Joshi

## License

This project is available under the MIT License.
