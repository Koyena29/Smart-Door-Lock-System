# Smart Door Lock System

**Keyless entry with an Arduino Uno: type the PIN, and the door unlocks itself.**

Physical keys can be lost, stolen or copied. This project replaces them with a 4-digit PIN entered on a 4x4 keypad. A correct PIN lights the green LED, sounds a beep and turns a servo to unlock the door, which locks again after 5 seconds. A wrong PIN keeps the door locked and triggers the red LED and a warning tone. A 16x2 LCD guides the user at every step.

Designed and simulated in Tinkercad Circuits using low-cost, open-source hardware.

![Circuit](images/circuit.png)

## Features

- 4-digit PIN entry on a 4x4 matrix keypad
- Status messages on a 16x2 LCD
- Servo-based lock with automatic re-lock
- Green LED and beep on success; red LED and low tone on a wrong PIN

## Components

Arduino Uno, 4x4 keypad, 16x2 LCD, servo motor, piezo buzzer, red and green LEDs, resistors, jumper wires.

## Pin connections

| Part | Arduino pin |
|---|---|
| LCD RS, E, D4-D7 | 12, 11, 5, 4, 3, 2 |
| Keypad rows 1-4 | A0, A1, A2, A3 |
| Keypad columns 1-4 | A4, A5, 6, 7 |
| Buzzer | 8 |
| Green LED | 9 |
| Red LED | 10 |
| Servo signal | 13 |

## How to run

**Arduino IDE**
1. Install the `Keypad` library (by Mark Stanley and Alexander Brevig) from the Library Manager. Also install `LiquidCrystal` and `Servo` if they are missing.
2. Open `SmartDoorLock/SmartDoorLock.ino`.
3. Select **Arduino Uno** and your port, then upload.

**Tinkercad:** wire the circuit as in the table, paste the sketch into the code editor (Text mode) and start the simulation.

The demo PIN is `1245`.

## Flowchart

<img src="images/flowchart.png" alt="Flowchart" width="500">

## Sample output (Tinkercad)

| Startup | Waiting for PIN |
|---|---|
| ![Startup](images/01-startup.png) | ![Enter password](images/02-enter-password.png) |
| **Correct PIN** | **Wrong PIN** |
| ![Granted](images/03-access-granted.png) | ![Wrong](images/04-wrong-password.png) |

## Limitations

- The PIN is hardcoded and shown on the LCD as you type.
- There is no lockout after repeated wrong attempts.

## Future scope

IoT/cloud monitoring, biometric authentication, a mobile app, solar power, and multi-user control for larger buildings.

## Author

Koyena Ghorui, NIELIT A-Level project
