# IoT-Based Library Management System

![IoT-Based Library Management System](Screenshots/cover.png)

An RFID-enabled Library Management System developed as an **Object-Oriented Programming (OOP) semester project** using C++, Qt Creator, Arduino Nano, and RC522 RFID technology.

## Overview

The IoT-Based Library Management System is designed to simplify library operations through RFID-based book identification and a desktop graphical user interface.

The system integrates an Arduino Nano with an RC522 RFID reader to identify books using their unique RFID tags. The Arduino communicates with the Qt desktop application through serial communication.

The application manages books, library users, issuing, returning, and inventory records. Text files are used for persistent data storage.

## Features

- Book registration and management
- Library user registration
- RFID-based book identification
- Book issuing and returning
- Book and user search
- Library inventory management
- Text-file-based data storage
- Desktop graphical user interface

## Technologies Used

| Technology | Purpose |
|---|---|
| C++ | Application development |
| Object-Oriented Programming | Software design |
| Qt Creator / Qt 6 | Desktop GUI |
| Arduino Nano | Hardware controller |
| MFRC522 RC522 | RFID identification |
| SPI | RFID communication |
| Serial Communication | Arduino-to-PC communication |
| Text Files | Persistent data storage |

## Hardware Components

- Arduino Nano
- MFRC522 RFID Reader
- RFID Cards / Tags
- Buzzer
- Jumper wires

## Hardware Wiring

### RC522 RFID Reader → Arduino Nano

| RC522 Pin | Arduino Nano Pin |
|---|---|
| SDA / SS | D10 |
| SCK | D13 |
| MOSI | D11 |
| MISO | D12 |
| IRQ | Not connected |
| GND | GND |
| RST | D9 |
| 3.3V | 3.3V |

### Buzzer → Arduino Nano

| Buzzer Pin | Arduino Nano Pin |
|---|---|
| Positive (+) | D2 |
| Negative (-) | GND |

**Hardware Note:** The RC522 operates at 3.3V. Never connect its VCC to 5V. A suitable logic-level shifter is recommended between the 5V Arduino Nano outputs and the RC522 input signals. Use an appropriate driver if your buzzer requires more current than an Arduino GPIO can provide.

## Arduino Firmware Setup

1. Install the Arduino IDE.
2. Install the MFRC522 library through Library Manager.
3. Open `Arduino/RFID_Reader/RFID_Reader.ino`.
4. Select Arduino Nano as the target board.
5. Select the appropriate COM port.
6. Upload the firmware.
7. Open Serial Monitor at 9600 baud.
8. Scan an RFID card or tag to read its UID.

## Serial Communication

The Arduino communicates with the Qt desktop application through USB serial communication.

| Parameter | Configuration |
|---|---|
| Baud Rate | 9600 |
| RFID Reader | MFRC522 |
| Communication | USB Serial |
| Arduino | Nano |

When an RFID card is detected, its UID is transmitted through the serial interface. The buzzer provides audio feedback after a successful scan.

## Data Storage

The current implementation uses **text-file-based storage** for saving and retrieving library records.

No SQL database is used in this version.

## Project Structure

```text
IoT-Library-Management-System/
│
├── Arduino/
│   └── RFID_Reader/
│       └── RFID_Reader.ino
│
├── Qt_Application/
│   └── (Qt application source files)
│
├── Data/
│   └── (Text-based data files)
│
├── Documentation/
│
├── Screenshots/
│   └── cover.png
│
├── README.md
└── .gitignore
```

## Team Members

- **Suhaib Ahmad**
- **Muhammad Rehan Khan**

## Academic Context

Developed as a semester project for the **Object-Oriented Programming (OOP)** course.

The project demonstrates the practical application of C++, object-oriented programming, GUI development, file handling, hardware interfacing, and serial communication.

## Future Improvements

- Database integration
- Advanced reporting and analytics
- Enhanced user authentication
- Improved inventory management
- Additional RFID-based automation