# Secure Evidence Safety Box

A production-ready, sensor-based embedded security system designed for secure evidence and document storage.  
The system integrates digital access control, tamper detection, environmental monitoring, GPS location logging, and Bluetooth-based remote monitoring through a menu-driven OLED interface.

## Features

### Physical Security System
- 4-digit PIN-based electronic locking mechanism
- Secure PIN change process with old PIN verification
- Random PIN (one-time PIN) generation for temporary access
- Automatic door re-lock after successful unlocking
- Wrong PIN detection with buzzer alert and OLED warning
- Universal * key for back navigation across all menus
- PIN stored permanently using non-volatile EEPROM

### Tamper Detection System
- Real-time tamper detection using MPU6050 accelerometer
- Detects abnormal conditions such as:
  - Box tilt greater than 90 degrees
  - Sudden vibration or shaking along X, Y, and Z axes
- Immediate buzzer alarm for tamper events
- Tamper alerts sent to mobile device via Bluetooth

### Environmental Monitoring
- Continuous monitoring using BME680 environmental sensor
- Measures:
  - Temperature
  - Humidity
  - Gas resistance (air quality in KΩ)
- User-configurable threshold values
- Automatic alert when thresholds are exceeded
- Threshold values stored permanently in EEPROM

### GPS Logging
- GPS location fetched through mobile phone via Bluetooth
- Supports:
  - GPS:<location> formatted input
  - Plain text location input
- OLED displays last known GPS location (up to 20 characters)
- Fetching status indication with automatic timeout

### Bluetooth Connectivity (HC-05)
- Two-way wireless communication with mobile devices
- Live sensor data transmission at regular intervals
- Remote PIN sharing and GPS updates
- Instant alerts for tamper and sensor violations

### OLED User Interface
- 1.3-inch OLED display using U8G2 library
- Multi-level menu-driven interface
- 4×4 keypad-based navigation
- Masked PIN entry for privacy
- Clear visual feedback for all user actions

## User Roles

### Authorized User
- Unlock system using stored PIN or random PIN
- View lock status and live sensor values
- Change PIN securely
- Fetch and view GPS location
- Configure safe environmental threshold limits

### Monitoring Device (Mobile via Bluetooth)
- Receive live temperature, humidity, and gas values
- Receive tamper and threshold alert notifications
- Receive and store GPS location updates
- Receive stored and random PINs

## Bluetooth Commands

### Input (Received by System)
- GPS:<location_text>
- GPS_REQUEST
- REQUEST_PINS
- Plain text location (example: BGSCET Malleshwaram)

### Output (Sent by System)
- GPS STORED:<location>
- STORED_PIN:<pin>
- RANDOM_PIN:<pin>
- PIN_CHANGED
- SENSOR ALERT
- TAMPER DETECTED

### Auto Status Update (Every 5 Seconds)

## System Workflow
- System powers on and initializes sensors, display, and communication modules
- Box remains locked by default
- User navigates menus using keypad and OLED display
- Unlocking allowed only with valid PIN or random PIN
- Sensors continuously monitor environmental and physical conditions
- Alerts generated instantly for unsafe or tampered conditions
- Bluetooth sends live data and warnings to connected mobile device
- All configurations remain saved after power loss using EEPROM
  
## Hardware Components
- Arduino Mega or ESP32 Microcontroller
- BME680 Environmental Sensor
- MPU6050 Accelerometer
- 1.3-inch OLED Display (SH1106)
- 4×4 Matrix Keypad
- HC-05 Bluetooth Module
- Relay Module for door lock control
- Buzzer
- Internal EEPROM

## Applications
- Police and forensic evidence storage
- College and research laboratories
- Secure document and file storage
- Controlled-access lockers and vaults
- Embedded systems and security demonstrations
- Academic and final-year engineering projects
  
## Technology Stack
- Programming: Embedded C / Arduino Framework
- Display: U8G2 Graphics Library
- Sensors: Adafruit Sensor Libraries
- Communication: Bluetooth (HC-05), SoftwareSerial
- Storage: EEPROM (Non-volatile memory)

## Future Enhancements
- GSM module for SMS alerts
- Mobile application for monitoring
- Cloud-based data logging
- Camera integration for access logging
- Biometric authentication (Fingerprint or Face ID)

## License
This project is created for educational, academic, and demonstration purposes.  
Free to modify and enhance with proper credit.
