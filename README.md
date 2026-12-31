# GDSC-Password-Security-System
# ESP32 Smart Security System

## 1. Project Description
A password-protected smart safe/door lock built with an ESP32 DevKit v1, a 4x4 membrane keypad, a 16x2 I2C LCD display, a servo motor lock mechanism, and red/green status LEDs. The system stores its 4-digit password in non-volatile flash memory (`Preferences`), supports in-place password changes, automatically re-locks after 5 seconds, and enforces a 30-second lockout after 3 consecutive failed attempts.

## 2. Objective
- Implement a reliable, microcontroller-based digital lock using a 4x4 matrix keypad.
- Provide clear real-time user feedback via a 16x2 I2C LCD, status LEDs, and Serial Monitor logs.
- Persist user-updated passwords across power cycles and resets using the ESP32 `Preferences` library.
- Prevent brute-force guessing with a timed lockout mechanism after repeated wrong attempts.

## 3. Components Required
- **ESP32 DevKit v1** (1)
- **4x4 Membrane Keypad** (1)
- **16x2 LCD with I2C Interface (`0x27`)** (1)
- **Micro Servo Motor** (1)
- **Red LED** (1)
- **Green LED** (1)
- **220 Ω Resistors** (2)
- Connecting wires

## 4. Circuit Connections

| Component | Component Pin | ESP32 Pin |
| :--- | :--- | :--- |
| **4x4 Keypad** | R1 | `D13` (GPIO 13) |
| | R2 | `D14` (GPIO 14) |
| | R3 | `D33` (GPIO 33) |
| | R4 | `D4` (GPIO 4) |
| | C1 | `D18` (GPIO 18) |
| | C2 | `D19` (GPIO 19) |
| | C3 | `D21` (GPIO 21) |
| | C4 | `D32` (GPIO 32) |
| **16x2 I2C LCD** | SDA | `D23` (GPIO 23) |
| | SCL | `D22` (GPIO 22) |
| | VCC | `VIN` (5V) |
| | GND | `GND` |
| **Servo Motor** | PWM (Signal) | `D27` (GPIO 27) |
| | V+ | `VIN` (5V) |
| | GND | `GND` |
| **Red LED** | Anode (via 220 Ω resistor) | `D25` (GPIO 25) |
| | Cathode | `GND` |
| **Green LED** | Anode (via 220 Ω resistor) | `D26` (GPIO 26) |
| | Cathode | `GND` |

## 5. Working Principle
1. On startup, the ESP32 initializes I2C, the 16x2 LCD, the servo (set to the locked position `0°`), status LEDs (Red **ON**, Green **OFF**), and loads the saved 4-digit password from flash memory via `Preferences` (defaulting to **`1234`** if none is saved).
2. The user enters digits (`0–9`) on the keypad; masked asterisks (`*`) appear on the LCD.
3. Key functions:
   - **`*`** — Clears the currently entered digits.
   - **`#`** — Submits the entered 4-digit password.
   - **`A`** — Starts the password-change sequence (available in Normal mode).
4. When the submitted password matches, the servo rotates to `90°` (unlocked), the green LED turns **ON**, the red LED turns **OFF**, and the safe automatically re-locks after **5 seconds**.
5. Three consecutive wrong entries trigger a **30-second lockout** with a live countdown on the LCD and a blinking red LED.

## 6. Four Operating Modes
1. **Normal Entry Mode (`NORMAL_MODE`):** The default locked state. Prompts `ENTER PASSWORD` and waits for a 4-digit PIN followed by `#` to unlock the servo for 5 seconds.
2. **Verify Old Password Mode (`VERIFY_OLD_PASSWORD`):** Activated by pressing **`A`** in Normal Mode. Prompts `CHANGE PASSWORD / Old pass:` and verifies the current password before allowing an update.
3. **Enter New Password Mode (`ENTER_NEW_PASSWORD`):** Entered after the old password is verified. Prompts `PASS VERIFIED / New pass:` and saves the new 4-digit password to ESP32 flash memory (`Preferences`).
4. **Lockout Mode (`lockedOut`):** Triggered automatically after **3 consecutive wrong attempts**. Disables keypad input for **30 seconds**, blinks the red LED, and displays the remaining countdown on the LCD before returning to Normal Entry Mode.

## 7. Instructions to Run the Project
1. Open the project in the **Wokwi Simulator** (or Arduino IDE configured for `ESP32 Dev Module`).
2. Install the required libraries (in Wokwi, add them to `libraries.txt` or via the Library Manager):
   - `Keypad`
   - `ESP32Servo`
   - `LiquidCrystal I2C`
3. Paste the provided `sketch.ino` and `diagram.json` into their respective tabs.
4. Start the simulation and open the **Serial Monitor** at **`115200` baud** to view key presses and status messages.
5. Test using the default password **`1234`**, press **`#`** to unlock, **`*`** to clear input, and **`A`** to change the password.

## 8. Wokwi Simulation Link
[Open Simulation](https://attendence-tracker-fde55-default-rtdb.firebaseio.com/)
