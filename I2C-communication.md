# Setup I2C communication
To set up an I2C communication link between a Raspberry Pi Zero W and an Arduino Nano using Python3, you will need to follow these steps:

Connect the hardware using logic level converter:
1. Connect the GND pins of the Raspberry Pi and Arduino Nano.
2. Via logic level converter, connect the SDA pin of the Raspberry Pi to the A4 pin of the Arduino Nano.
3. Via logic level converter, connect the SCL pin of the Raspberry Pi to the A5 pin of the Arduino Nano.
4. Connect the 5V and 3.3V levels on the logic level converters.

![image](https://user-images.githubusercontent.com/22202747/230910742-f09cb0d6-3115-4fe0-90d4-656481bee74e.png)


Enable I2C on Raspberry Pi:
1. Open the terminal and run `sudo raspi-config`.
2. Select "Interfacing Options" and then "I2C".
3. Enable I2C and exit the configuration tool.

Install necessary packages:
1. Open the terminal and run sudo apt-get update.
2. Run `sudo apt-get install python3-smbus`.
3. Run `sudo apt-get install i2c-tools`.

Enable I2C on Arduino:
1. Set Arduino to slave with address 8 on i2c bus.
2. Run code.

Verify connection:
1. Connect the Raspberry Pi and Arduino Nano to power.
2. Open the terminal and run `sudo i2cdetect -y 1`.
3. You should see the I2C address of the Arduino Nano in the output.

# Code
Arduino code:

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

Raspberry Pi code: 

	#   Raspberry Pi I2c Master for Arduino Slave
	#   i2c_master_pi.py
	#   Connects to Arduino via I2C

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