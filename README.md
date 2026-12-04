# Telegram-based Control for IoT Devices and Sensors

Control LEDs and a DC fan from Telegram, and read temperature and humidity, using an ESP8266 (NodeMCU V1.0) and a DHT11 sensor.

## Features
- **Manual Mode:** turn the blue, red and green LEDs on or off, turn the DC fan on, off or at about 50% speed, read temperature and humidity, and check the state of every output with `Status`.
- **Automatic Mode:** reads the DHT11 every 2 minutes, sends the values to the chat, and sets the outputs by temperature:

| Temperature | Blue (D0) | Red (D1) | Green (D2) | Fan (D3) |
|---|---|---|---|---|
| <= 25 C | ON | OFF | OFF | OFF |
| 25 to 30 C | OFF | ON | OFF | about 63% (PWM 160) |
| > 30 C | OFF | OFF | ON | ON |

  The fan also turns on when humidity is above 50%. Send any text message to leave Automatic Mode.
- Only the chat IDs listed in `ALLOWED_CHAT_IDS` can control the board. Everyone else gets "Not authorized."
- If the DHT11 read fails, the bot reports it instead of acting on bad data.

## Hardware
| Part | Pin |
|---|---|
| NodeMCU V1.0 (ESP8266) | |
| Blue LED | D0 |
| Red LED | D1 |
| Green LED | D2 |
| DC fan | D3 (drive it through a transistor or driver, not directly from the pin) |
| DHT11 sensor | D4 |

## Circuit Diagram
<img width="642" height="369" alt="image" src="https://github.com/user-attachments/assets/a038ead8-43f9-4880-af27-1931a4f6d1de" />

## Final Prototype
<img width="612" height="667" alt="image" src="https://github.com/user-attachments/assets/e7056da3-9655-4f46-af46-804e66260d32" />

## Setup
1. Install the Arduino IDE and the ESP8266 board package.
2. Install the libraries **CTBot** and a **DHT** library that provides `dht.setup()` and `getTemperature()` (for example "DHT sensor library for ESPx").
3. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token.
4. Get your own chat ID from [@userinfobot](https://t.me/userinfobot).
5. In `Telegram_bot_code.ino`, set `ssid`, `pass`, `token` and `ALLOWED_CHAT_IDS`.
6. Select the NodeMCU 1.0 board, upload, and open the Serial Monitor at 115200 baud.

**Never commit your real token or Wi-Fi password.** If a token is ever pushed, revoke it in @BotFather (`/revoke`).

## Usage
Send any message to see the menu, then:
`Automatic Mode`, `Manual Mode`, `Turn on blue light`, `Turn off blue light`, `Turn on red light`, `Turn off red light`, `Turn on green light`, `Turn off green light`, `Turn on DC fan`, `Turn off DC fan`, `Turn on DC fan 50% speed`, `Display temperature and humidity`, `Status`.

## Tech
ESP8266 (NodeMCU), Arduino C++, CTBot, DHT11, Telegram Bot API.
