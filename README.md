# Smart Door Lock System

**Keyless entry with an Arduino Uno: type the PIN, and the door unlocks itself.**

Physical keys can be lost, stolen, or copied. This project replaces them with a 4-digit PIN entered on a 4×4 matrix keypad. A correct PIN lights the green LED, sounds a confirmation beep, and rotates a servo motor to unlock the door, which automatically re-locks after 5 seconds. A wrong PIN keeps the door locked and triggers the red LED alongside a warning tone. A 16×2 LCD guides the user at every step.

Designed and simulated in Tinkercad Circuits using low-cost, open-source hardware.

## Features

- **4-Digit PIN Authentication:** Keyless entry via a 4×4 matrix keypad.
- **Real-Time Visual Guidance:** Step-by-step status messages displayed on a 16×2 LCD.
- **Automated Servo Locking:** Rotates to `90°` to unlock on a valid PIN and automatically returns to `0°` after 5 seconds.
- **Audio-Visual Alerts:** Green LED and confirmation beep on access granted; red LED and low warning tone on an incorrect PIN.

## Components

- Arduino Uno (ATmega328P)
- 4×4 Matrix Keypad
- 16×2 Liquid Crystal Display (LCD)
- Micro Servo Motor
- Piezo Buzzer
- Red and Green LEDs
- Current-limiting Resistors & Jumper Wires

## Pin Connections

| Component / Part | Arduino Pin |
|---|---|
| LCD `RS, E, D4–D7` | `12, 11, 5, 4, 3, 2` |
| Keypad Rows `1–4` | `A0, A1, A2, A3` |
| Keypad Columns `1–4` | `A4, A5, 6, 7` |
| Piezo Buzzer | `8` |
| Green LED | `9` |
| Red LED | `10` |
| Servo Motor Signal | `13` |

## How to Run

### Arduino IDE
1. Install the **Keypad** library (by Mark Stanley and Alexander Brevig) from the Arduino Library Manager. Ensure **LiquidCrystal** and **Servo** are also installed.
2. Open `SmartDoorLock/SmartDoorLock.ino`.
3. Select **Arduino Uno** and your active COM port, then click **Upload**.

### Tinkercad Circuits
1. Wire the components according to the pin connections table above.
2. Paste the sketch into the Tinkercad Code Editor (**Text** mode).
3. Click **Start Simulation**.

> **Default Demo PIN:** `1245`

## System Behavior & Expected Output

| Stage | LCD Message | Servo State | LED & Buzzer Status |
|---|---|---|---|
| **Startup** | `Smart Home Lock` | `0°` (Locked) | LEDs OFF, silent (2s) |
| **Ready** | `Enter Password` | `0°` (Locked) | LEDs OFF, awaiting 4 digits |
| **Correct PIN (`1245`)** | `Access Granted` | `90°` (Unlocked for 5s, then `0°`) | Green LED ON + short confirmation beep |
| **Wrong PIN** | `Wrong Password` | `0°` (Remains Locked) | Red LED ON + low warning tone (1s) |

## Limitations

- The master PIN is hardcoded in the sketch and entered digits are displayed directly on the LCD.
- There is no temporary lockout mechanism after multiple consecutive incorrect attempts.

## Future Scope

- **IoT & Cloud Monitoring:** Remote locking/unlocking and live access logs via Wi-Fi/ESP32.
- **Biometric Authentication:** Adding fingerprint or RFID scanners for multi-factor security.
- **Mobile App Connectivity:** Dynamic user permissions and temporary digital guest PINs.
- **Power & Scalability:** Solar/battery backup for off-grid use and centralized control for larger buildings.

## Author

**Koyena Ghorui**  
NIELIT A-Level Project | [GitHub](https://github.com/Koyena29)
