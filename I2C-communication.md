Communication between the Raspberry Pi and the Arduino is via I2C. This is a 2-wire communication link. 

# Hardware
The Arduino operates at 5V level and the Raspberry Pi operates at 3.3V level. To connect the I2C link between the controllers, a logic level converter which results in a bi-directional conversion from the 5V to 3.3V level. 

Connect the hardware using **logic level converter**:
1. Connect the GND pins of the Raspberry Pi and Arduino Nano.
2. Via logic level converter, connect the SDA pin of the Raspberry Pi to the A4 pin of the Arduino Nano.
3. Via logic level converter, connect the SCL pin of the Raspberry Pi to the A5 pin of the Arduino Nano.
4. Connect the 5V and 3.3V levels on the logic level converters.

![image](https://user-images.githubusercontent.com/22202747/230910742-f09cb0d6-3115-4fe0-90d4-656481bee74e.png)

# I2C communication settings
## Arduino
The Arduino operates as a slave on the I2C bus. 

To enable I2C on Arduino:
1. Set Arduino to slave with address `0x8` on i2c bus.
2. Run code.

## Raspberry Pi
Enable I2C on Raspberry Pi:
1. Open the terminal and run `sudo raspi-config`.
2. Select "Interfacing Options" and then "I2C".
3. Enable I2C and exit the configuration tool.

Install necessary Raspberry Pi packages. In the terminal using `apt-get` install the packages `python3-smbus` and `i2c-tools`
```bash
$ sudo apt-get update
$ sudo apt-get install python3-smbus
$ sudo apt-get install i2c-tools
```
To verify connection between the Raspberry Pi I2C master and the Arduino slave, connect the Raspberry Pi and Arduino Nano and power on.
In the terminal run `i2cdetect` and detect the I2C slaves.
```bash
$ sudo i2cdetect -y 1`
```
You should see the I2C address of the Arduino Nano in the output.


# Code
## Arduino
```c
/*
  Arduino Slave to Raspberry Pi Master
  i2c_slave_ard.ino
  Connects to Raspberry Pi via I2c
*/

// Include the wire library for I2C
#include <Wire.h>

// LED on pin 13
const int ledPin = 13;

void setup() {
  // Join I2C bus as slave with address 8 
  Wire.begin(0x8);
  }
```

## Raspberry Pi
```c
// Raspberry Pi I2c Master for Arduino Slave
// i2c_master_pi.py
// Connects to Arduino via I2C

from smbus import SMBus

addr = 0x8      # bus address slave
bus = SMBus(1)  # indicates /dev/i2c-1

numb = 1

print ("Enter 1 for ON or 0 for OFF")
while numb == 1:
	ledstate = input(">>>>   ")
	
	if ledstate == "1":
		bus.write_byte(addr, 0x1) # switch light ON
	elif ledstate == "0":
		bus.write_byte(addr, 0x0) # switch light OFF
	else: 
		numb = 0
```