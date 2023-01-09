# Intro
The controller for controlling the mechanical movement of the tank is an Arduino Nano v3.0

# Arduino Nano v3.0
![image](https://user-images.githubusercontent.com/22202747/211226815-2c4d1bc1-0c62-449a-85fd-093ee4e4bbc6.png)


Microcontroller | ATmega328 (old version)
-- | --
Architecture | AVR
Operating Voltage | 5 V
Flash Memory | 32 KB of which 2 KB used by bootloader
SRAM | 2 KB
Clock Speed | 16 MHz
Analog IN Pins | 8
EEPROM | 1 KB
DC Current per I/O Pins | 40 mA (I/O Pins)
Input Voltage | 7-12V
Digital I/O Pins | 22 (6 of which are PWM)
PWM Output | 6
Power Consumption | 19 mA
PCB Size | 18 x 45 mm
Weight | 7 g
Product Code | A000005

[info](https://www.electronicshub.org/arduino-nano-pinout/)

[store](https://store.arduino.cc/products/arduino-nano)

## Pinout
![image](https://user-images.githubusercontent.com/22202747/211226018-f9bd11e5-39a1-4e15-a091-6b1e7656240e.png)

[Changing frequency PWM pins](https://www.etechnophiles.com/how-to-change-the-pwm-frequency-of-arduino-nano/)

## Communication

Interface | Pins
-- | --
Serial (TTL) | Digital IO pins 0 (Rx), 1 (TX)
I2C | Analog pins A4 (SDA) & A5 (SCK)
SPI | Digital IO pins 10 (SS), 11 (MOSI), 12 (MISO), 13 (SCK)

## Powering up
The Arduino has an onboard regulator on the Vin (30) pin, which can regulate an input of 6V to 20 V to the control +5V. This is a linear regulator, which has increased losses at higher voltages.

The preference is to supply a regulated +5V sypply directly to the 5V (27) pin. 

## Information
*[MIT best coding practices](https://sites.google.com/site/2007arduino/arduino-language?authuser=0)