# Intro
The controller for controlling the mechanical movement of the tank is an Arduino Nano v3.0

# Arduino Nano v3.0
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

![image](https://github.com/SergeGit/rc-tank-platform/assets/22202747/ae81773f-ad3f-4d98-8f0e-f566182ea8d4)


[Changing frequency PWM pins](https://www.etechnophiles.com/how-to-change-the-pwm-frequency-of-arduino-nano/)

## Pin Description
For pin description of Arduino Nano, let us assume some basic numbering. Let the numbering begin with the TX Pin (D1). So, TX is Pin 1 RX is Pin 2, RST is Pin 3 and so on. On the other side, D13 is Pin 16, 3V3 is Pin 17 etc.

With this information, let us now see the pin description of Arduino Nano.
Pin Number | Pin Name | Description | Alternative Functions
-- | -- | -- | --
1 | TX / D1 | Digital IO Pin 1Serial TX Pin | Generally used as TX
2 | RX / D0 | Digital IO Pin 0Serial RX Pin | Generally used as RX
3 | RST | Reset (Active LOW) |  
4 | GND | Ground |  
5 | D2 | Digital IO Pin 2 |  
6 | D3 | Digital IO Pin 3 | Timer (OC2B)
7 | D4 | Digital IO Pin 4 | Timer (T0/XCK)
8 | D5 | Digital IO Pin 5 | Timer (OC0B/T1)
9 | D6 | Digital IO Pin 6 |  
10 | D7 | Digital IO Pin 7 |  
11 | D8 | Digital IO Pin 8 | Timer (CLK0/ICP1)
12 | D9 | Digital IO Pin 9 | Timer (OC1A)
13 | D10 | Digital IO Pin 10 | Timer (OC1B)
14 | D11 | Digital IO Pin 11 | SPI (MOSI) Timer (OC2A)
15 | D12 | Digital IO Pin 12 | SPI (MISO)
16 | D13 | Digital IO Pin 13 | SPI (SCK)
17 | 3V3 | Power |  
18 | AREF | Analog Reference |  
19 | A0 | Analog Input 0 |  
20 | A1 | Analog Input 1 |  
21 | A2 | Analog Input 2 |  
22 | A3 | Analog Input 3 |  
23 | A4 | Analog Input 4 | I2C (SDA)
24 | A5 | Analog Input 5 | I2C (SCL)
25 | A6 | Analog Input 6 |  
26 | A7 | Analog Input 7 |  
27 | 5V | +5V Input / Output (regulated) |  
28 | RST | Reset (Active LOW) |  
29 | GND | Ground |  
30 | VIN | Unregulated Supply |  

The following table describes the pins of the ICSP Connector.

MISO | Master In Slave Out (Input or Output)
-- | --
5V | Supply
SCK | Clock (from Master to Slave)
MOSI | Master Out Slave In (Input or Output)
RESET | Reset (Active LOW)
GND | Ground

## Communication

Interface | Pins
-- | --
Serial (TTL) | Digital IO pins 0 (Rx), 1 (TX)
I2C | Analog pins A4 (SDA) & A5 (SCK)
SPI | Digital IO pins 10 (SS), 11 (MOSI), 12 (MISO), 13 (SCK)

## Powering up
The Arduino has an onboard regulator on the Vin (30) pin, which can regulate an input of 7 - 12V to the control +5V. This is a linear regulator, which has increased losses at higher voltages.

The preference is to supply a regulated +5V supply directly to the 5V (27) pin. 

## Information
*[MIT best coding practices](https://sites.google.com/site/2007arduino/arduino-language?authuser=0)
* [Diy projects](https://diyi0t.com/control-dc-motor-without-ic-motor-driver/)

# Arduino Tank project wiring
The following wiring is used for the functions of the tank

|Pin Number | Pin Name | Description | RC Tank Functions | Location
|-- | -- | -- | -- | --
|1 | TX / D1 | Digital IO Pin 1 Serial TX Pin | 
|2 | RX / D0 | Digital IO Pin 0 Serial RX Pin | 
|3 | RST | Reset (Active LOW) |  
|4 | GND | Ground |  
|5 | D2 | Digital IO Pin 2 | **Turret rotation** In1 
|6 | D3 | Digital IO Pin 3 | **Track L ctrl** PWM M1A
|7 | D4 | Digital IO Pin 4 | **Turret rotation** In2
|8 | D5 | Digital IO Pin 5 | **Turret rotation** PWM ENA
|9 | D6 | Digital IO Pin 6 | **Turret elevation** PWM ENB 
|10 | D7 | Digital IO Pin 7 | **Turret elevation** In3 
|11 | D8 | Digital IO Pin 8 | **Turret elevation** In4
|12 | D9 | Digital IO Pin 9 | **Track L ctrl** PWM M1B
|13 | D10 | Digital IO Pin 10 | **Track R ctrl** PWM M2A
|14 | D11 | Digital IO Pin 11 | **Track R ctrl** PWM M2B
|15 | D12 | Digital IO Pin 12 | **Fire ctrl** Fire cmd | **Slip ring**
|16 | D13 | Digital IO Pin 13 | **Fire ctrl** Fire status | **Slip ring**
|17 | 3V3 | Power |  
|18 | AREF | Analog Reference |  
|19 | A0 | Analog Pin 0 | **Relay control** (digital) | Power board
|20 | A1 | Analog Pin 1 | **Battery measurement** | Power board
|21 | A2 | Analog Pin 2 | **Lights** front (digital) 
|22 | A3 | Analog Pin 3 | **Laser LED** (digital) | **Slip ring** 
|23 | A4 | Analog Pin 4 | **I2C** (SDA) | **Slip ring**
|24 | A5 | Analog Pin 5 | **I2C** (SCL) | **Slip ring**
|25 | A6 | Analog Pin 6 | spare | **Slip ring** 
|26 | A7 | Analog Pin 7 | **Lights** back (digital) 
|27 | 5V | +5V Input / Output (regulated) |  **UBEC** +5V regulated
|28 | RST | Reset (Active LOW) |  
|29 | GND | Ground | **UBEC** GND 
|30 | VIN | Unregulated Supply |  


![image](https://user-images.githubusercontent.com/22202747/230421238-d5337bff-945d-47d2-a740-ac0b6732fc66.png)


## Power control circuit
The power control circuitry has the function to control the different movements and lights in the tank. It does this by controlling the battery voltage and the control voltage to the different applications. The components consist of:
 * Arduino Nano (hardware controller)
 * L293D motor drivers (Turret rotation and elevation)
 * ULN2001 Darlington transistor array (Motor fire control)