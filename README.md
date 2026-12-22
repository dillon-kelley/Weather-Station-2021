# Weather Station (2021)

Two ESP32 boards that talk to each other over ESP-NOW. The outdoor unit reads a DHT11 (humidity) and a BMP180 (temperature and pressure) and sends the readings to an indoor unit.

Full write-up, including the 3D printed radiation shield: [dskelley.com/Weather_Station.html](https://www.dskelley.com/Weather_Station.html)

**Status:** abandoned. The receiver prints readings to serial, but its OLED code is unfinished. The message has a rainfall field, but there is no rain gauge code here.

## Files
- `Transmitter/`: outdoor unit
- `Reciever/`: indoor unit
- `Test Code/`: ESP-NOW tests, and a sketch that prints a board's MAC address
- `Legacy/`: older troubleshooting code

## Setup
1. Run `Test Code/MAC_Address.ino` on the indoor board to get its MAC address.
2. Put that address in `broadcastAddress1` in the transmitter sketch.
3. Flash both boards from the Arduino IDE.

## Credits
The ESP-NOW code is based on [Random Nerd Tutorials](https://RandomNerdTutorials.com/esp-now-one-to-many-esp32-esp8266/) by Rui Santos.
