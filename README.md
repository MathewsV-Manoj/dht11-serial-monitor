# DHT11 Serial Monitor

A friendly first sensor project that prints temperature and humidity readings to the Arduino Serial Monitor.

## Hardware

- Arduino Uno or compatible board
- DHT11 sensor module
- Jumper wires

## Setup

1. Install the DHT sensor library by Adafruit from the Arduino Library Manager.
2. Connect DHT11 DATA to D2, VCC to 5 V, and GND to GND.
3. Upload dht11_serial_monitor.ino.
4. Open the Serial Monitor at 9600 baud.

The sketch checks for invalid reads, so it is a useful starting point for reliable sensor code.