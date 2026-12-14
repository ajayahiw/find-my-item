# FIND MY ITEM

A lost and found web app with an Arduino-based Bluetooth detector.

## Features
- Demo sign in and sign up
- Add lost or found items with place, date and photo
- Search items by name or place
- Ring a tagged item with a buzzer and LED
- Guard mode: alarm if the Bluetooth connection is lost

## Hardware
Arduino Uno or Nano, HC-05 Bluetooth module, active buzzer, LED, 220 ohm, 1k and 2k resistors, push button, jumper wires, 9 V battery.

| Part | Connect to |
|---|---|
| HC-05 VCC, GND | 5V, GND |
| HC-05 TXD | D10 |
| HC-05 RXD | D11 through 1k, with 2k from RXD to GND |
| HC-05 STATE | D4 |
| Buzzer | D8 and GND |
| LED with 220 ohm | D7 and GND |
| Push button | D2 and GND |

## How to run
1. Upload `lost_and_found_detector.ino` to the Arduino using the Arduino IDE.
2. Pair the HC-05 with your laptop (PIN is usually 1234 or 0000).
3. Open the website in Chrome or Edge and sign in.
4. Click **Connect device**, choose the HC-05 COM port, then click **Find item**.

Without a device, the control panel runs in demo mode.

## Technologies
HTML, CSS, JavaScript, Web Serial API, Arduino (C++)

## Limitations
- Bluetooth range is about 10 m and the device does not track location.
- Accounts and items are stored only in the user's browser. The sign in is a demo, so do not use a real password.
