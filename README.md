ESP32 Morse Code Typing Device
An ESP32-based project that lets you input Morse code using push buttons (dot, dash, space), with:
Real-time decoding into English letters
OLED display output
Buzzer feedback (audio tones)
Optional LED blink feedback

 Features
DOT, DASH, and SPACE buttons for typing Morse code.
Automatic decoding into letters and words.
Real-time display on a 0.96" OLED (SSD1306, I2C).
Buzzer + LED feedback for each keypress.
Lightweight code written in Arduino (C++).

 Hardware Components
ESP32 Dev Module
OLED Display (SSD1306, I2C)
Push Buttons × 3 (Dot, Dash, Space)
Active Buzzer
LED (optional)
Resistors: 220Ω (for LED), optional 10kΩ (if not using INPUT_PULLUP)
Breadboard + Jumper Wires

 Circuit Connections
Component	ESP32 Pin	Notes
Dot Button	GPIO14	One side to pin, other to GND (uses INPUT_PULLUP)
Dash Button	GPIO27	One side to pin, other to GND
Space Button	GPIO33	One side to pin, other to GND
Buzzer	GPIO25	Active buzzer, other pin to GND
LED (opt.)	GPIO26	With 220Ω resistor in series
OLED VCC	3.3V	Power
OLED GND	GND	Ground
OLED SCL	GPIO22	I2C Clock
OLED SDA	GPIO21	I2C Data

 Software Setup
Install Arduino IDE
Add ESP32 boards to Arduino IDE via Board Manager.
Install the following libraries via Library Manager:
Adafruit GFX
Adafruit SSD1306
Select Board → ESP32 Dev Module.
Upload the code (MorseCode.ino) to your ESP32.

How It Works
DOT button → adds “.” and plays short beep.
DASH button → adds “-” and plays long beep.
SPACE button → immediately inserts a space in decoded text.
After a short pause, input buffer is decoded into a letter.
After a long pause, a word space is added automatically.

Demo:

https://github.com/user-attachments/assets/4069ef2a-054c-43be-9860-348b408c9a5a

Applications
Learning Morse Code interactively.
Assistive communication device prototype.
Educational demo for IoT / Embedded Systems.
