# EthernetTester

Handheld field tester for Ethernet wall sockets and cabling. It brings up a link with DHCP or a static address, then pings a target and shows the round-trip time on a touchscreen. Firmware for an Arduino Mega 2560, written in C++ with the Arduino toolchain.

The on-screen interface is in Italian.

## What it does

- **DHCP or static address.** The first screen offers `DHCP` and `STATIC`. DHCP search gives up after 30 seconds and reports `NO DHCP`; a found lease shows `DHCP TROVATO` and the assigned IP, netmask and gateway.
- **Touch keypad.** For a static setup, IP, netmask and gateway are typed on an on-screen numeric keypad.
- **Ping.** Sends ICMP echo requests and prints the round-trip time of each reply in milliseconds, up to 5 replies or a 15-second timeout. Targets: `GOOGLE` (DNS lookup of `www.google.com`, with a hard-coded fallback address), `GW` (the gateway), or a custom address entered with `SET IP`.
- **Answers pings.** While idle on the main menu it replies to incoming echo requests and shows which address is pinging it.
- **Status indicators.** A dot in the corner is green when the board holds an IP address and red otherwise. A battery gauge is read from an analog input.
- **Reset.** `RST` restarts the board.

## Hardware and libraries

- Arduino Mega 2560 (the repo's `.vscode/arduino.json` targets `arduino:avr:mega`)
- ENC28J60 Ethernet controller over SPI
- 320×480 TFT touchscreen (the code comments reference an ILI9486 controller)
- Libraries: [EtherCard](https://github.com/njh/EtherCard), [MCUFRIEND_kbv](https://github.com/prenticedavid/MCUFRIEND_kbv), [Adafruit_GFX](https://github.com/adafruit/Adafruit-GFX-Library), [TouchScreen](https://github.com/adafruit/Adafruit_TouchScreen)

## Build

1. Install the four libraries above from the Arduino Library Manager.
2. Open `InterfacciaV2.1.ino` in the Arduino IDE. `DisplayModule.ino` and `EthernetModule.ino` in the same folder are compiled with it.
3. Select the Arduino Mega 2560 and its port, then upload. The touchscreen calibration constants (`TS_LEFT`, `TS_RT`, `TS_TOP`, `TS_BOT`) in `DisplayModule.ino` are specific to the original panel and may need adjusting.

## Source layout

| File | Role |
| :--- | :--- |
| `InterfacciaV2.1.ino` | `setup()` and `loop()`: menu state machine, DHCP and static flows, ping handling |
| `DisplayModule.ino` | Screens, buttons, numeric keypad, touch reading, battery gauge |
| `EthernetModule.ino` | ENC28J60 setup, DHCP and static configuration, ICMP ping |
