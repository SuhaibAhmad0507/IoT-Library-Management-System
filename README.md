# IoT-Based Library Management System

An RFID-enabled Library Management System developed as an **Object-Oriented Programming (OOP) semester project** using C++, Qt Creator, Arduino Nano, and RC522 RFID technology.

## Project Overview

The project aims to simplify library operations through RFID-based book identification and a desktop graphical user interface.

An Arduino Nano connected to an RC522 RFID reader reads the unique identifiers (UIDs) of RFID cards or tags and transmits them to the desktop application through serial communication.

The desktop application is developed using C++ and Qt Creator. Text files are used for persistent data storage.

## Technologies Used

- C++
- Object-Oriented Programming (OOP)
- Qt Creator / Qt 6
- Arduino Nano
- MFRC522 RFID Reader
- SPI Communication
- Serial Communication
- Text File Handling

## Features

- Book registration and management
- Library user registration
- RFID-based book identification
- Book issuing and returning
- Book search functionality
- Library inventory management
- Text-file-based data persistence

## Hardware Components

- Arduino Nano
- MFRC522 RFID Reader
- RFID Cards / Tags
- Buzzer
- Connecting wires

## Hardware Connections

### RC522 RFID Reader to Arduino Nano

| RC522 Pin | Arduino Nano |
|---|---|
| SDA / SS | D10 |
| SCK | D13 |
| MOSI | D11 |
| MISO | D12 |
| IRQ | Not Connected |
| GND | GND |
| RST | D9 |
| 3.3V | 3.3V |

### Buzzer to Arduino Nano

| Buzzer Pin | Arduino Nano |
|---|---|
| Positive (+) | D2 |
| Negative (-) | GND |

**Important:** The RC522 operates at 3.3V. Do not connect its power input to 5V. A suitable logic-level shifter is recommended between the 5V Arduino Nano outputs and the RC522 inputs.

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

The Arduino communicates with the desktop application through USB serial communication.

- Baud Rate: 9600
- Arduino Serial Output: RFID UID
- Buzzer Feedback: 100 ms beep after successful RFID reading

## Data Storage

The application uses text files for storing and retrieving library records. No SQL database is used in the current implementation.

## Project Structure

```text
IoT-Library-Management-System/
│
├── Arduino/
│   └── RFID_Reader/
│       └── RFID_Reader.ino
│
├── Qt_Application/
├── Data/
├── Documentation/
├── Screenshots/
├── README.md
└── .gitignore
```

## Team Members

- Suhaib Ahmad
- Muhammad Rehan Khan

## Academic Context

Developed as a semester project for the Object-Oriented Programming (OOP) course.

## Future Improvements

- Database integration
- Advanced library analytics and reporting
- Enhanced user authentication
- Improved inventory management
- Additional RFID-based automation

## License

MIT License
