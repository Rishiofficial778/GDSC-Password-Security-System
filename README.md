# GDSC-Password-Security-System
An ESP32-based smart lock using a 4x4 keypad, 16x2 I2C LCD, servo motor, and red/green LEDs. It stores a 4-digit PIN in flash memory (default 1234), lets users clear (*), submit (#), or change the password (A), auto-locks after 5 seconds, and triggers a 30-second lockout with a blinking red LED after 3 wrong attempts.
