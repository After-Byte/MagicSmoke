# Arduino UNO R3 pin capabilities

- **Microcontroller:** ATmega328P (16 MHz)
- **Logic level:** 5 V
- **Digital I/O pins:** 20 (D0 to D13, and A0 to A5)
- **PWM pins:** 6 (D3, D5, D6, D9, D10, D11), 8-bit with `analogWrite()`
- **Analog inputs:** 6 (A0 to A5), 10-bit, 0 to 1023

## I/O pins

| Pin | Port | PWM | ADC | I2C | SPI | UART | Max voltage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D0 | PD0 | - | - | - | - | RX | 5 V | - |
| D1 | PD1 | - | - | - | - | TX | 5 V | - |
| D2 | PD2 | - | - | - | - | - | 5 V | External interrupt INT0 |
| D3 | PD3 | Timer2 (OC2B) | - | - | - | - | 5 V | External interrupt INT1 |
| D4 | PD4 | - | - | - | - | - | 5 V | - |
| D5 | PD5 | Timer0 (OC0B) | - | - | - | - | 5 V | - |
| D6 | PD6 | Timer0 (OC0A) | - | - | - | - | 5 V | - |
| D7 | PD7 | - | - | - | - | - | 5 V | - |
| D8 | PB0 | - | - | - | - | - | 5 V | - |
| D9 | PB1 | Timer1 (OC1A) | - | - | - | - | 5 V | - |
| D10 | PB2 | Timer1 (OC1B) | - | - | SS | - | 5 V | - |
| D11 | PB3 | Timer2 (OC2A) | - | - | MOSI | - | 5 V | - |
| D12 | PB4 | - | - | - | MISO | - | 5 V | - |
| D13 | PB5 | - | - | - | SCK | - | 5 V | Built-in LED |
| A0 | PC0 | - | ADC0 | - | - | - | 5 V | Also works as digital pin 14 |
| A1 | PC1 | - | ADC1 | - | - | - | 5 V | Also works as digital pin 15 |
| A2 | PC2 | - | ADC2 | - | - | - | 5 V | Also works as digital pin 16 |
| A3 | PC3 | - | ADC3 | - | - | - | 5 V | Also works as digital pin 17 |
| A4 | PC4 | - | ADC4 | SDA | - | - | 5 V | Also works as digital pin 18 |
| A5 | PC5 | - | ADC5 | SCL | - | - | 5 V | Also works as digital pin 19 |

## Power and control pins

| Pin | Function | Voltage | Notes |
| --- | --- | --- | --- |
| VIN | Input supply | 7 to 12 V recommended | Goes through the on-board 5 V regulator |
| 5V | Regulated 5 V output | 5 V | |
| 3V3 | Regulated 3.3 V output | 3.3 V | 50 mA maximum |
| GND | Ground | 0 V | |
| IOREF | I/O reference for shields | 5 V | |
| AREF | External ADC reference | 0 to 5 V | Call `analogReference(EXTERNAL)` before `analogRead()` |
| RESET | Resets the board | 5 V | Active low |

## Limits for the simulator

- Recommended current per I/O pin is 20 mA. The absolute maximum is 40 mA.
- Total current through the VCC or GND pins must stay below 200 mA.
- Input voltage must stay between -0.5 V and VCC + 0.5 V.
- D0 and D1 are shared with the USB serial connection, so parts on these pins can disturb uploads and `Serial`.
- `Servo` uses Timer1 and disables PWM on D9 and D10. `tone()` uses Timer2 and affects PWM on D3 and D11.
- A4 and A5 are the same signals as the separate SDA and SCL header pins.

## Sources

- [Arduino UNO R3 documentation](https://docs.arduino.cc/hardware/uno-rev3/)
- [ATmega328P product page and datasheet](https://www.microchip.com/en-us/product/atmega328p)
