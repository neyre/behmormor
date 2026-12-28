A coffee roaster, loosely based off Larry Cotton's wobble-disk flour-sifter designs.

# BOM & Hardware Notes
- [Small Diameter Temp. Probe for Bean Temp Sensor](https://www.amazon.com/dp/B07MMWH4P9)
- [Cooling Fan](https://www.amazon.com/dp/B08LZKQZVC)
- Black & Decker AS6NG Cordless Screwdriver
- 5V 2A power brick
- [8 Cup Flour Sifter](https://www.amazon.com/dp/B09LLZ3LHD)
- [1850W Heat Gun](https://www.amazon.com/dp/B093QDR594)
- [MAX6675 Thermocouple Reading Modules](https://www.amazon.com/dp/B0915MWCHR)
- [ESP32 Module](https://www.amazon.com/gp/product/B09C5RDZ8G)

## ESP32 Notes

Programmed with Arduino IDE, Select "ESP32 Dev Module" as board type

## Artisan Settings
COM3
Baud 115200
Byte 8
Party N (None)
stopbits (1)
Timeout: 0.8 typically fine
ET (2)
BT (3)
Working in Celsius

## Putty Settings
COM3
Baud 115200
Bits 8
STop bits 1
Parity None
Flow Control None
In terminal settings:
Local echo: forec on
Local line editing: force on
Implicit CR/LF are OFF