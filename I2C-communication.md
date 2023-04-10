
To set up an I2C communication link between a Raspberry Pi Zero W and an Arduino Nano using Python3, you will need to follow these steps:

Connect the hardware:
1. Connect the GND pins of the Raspberry Pi and Arduino Nano.
2. Connect the SDA pin of the Raspberry Pi to the A4 pin of the Arduino Nano.
3. Connect the SCL pin of the Raspberry Pi to the A5 pin of the Arduino Nano.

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



	// Configure Arduino pins
	const int batteryMeasInput = A1;  	// Battery measurement on A1
	const int relayOutput = A0;  		// Battery relay output pin on A0

	// Parameters
	float R1 = 100000.0;    // resistance of R1 (100K - 99.2) -see text
	float R2 = 21800.0;     // resistance of R2 (22K - 21.90) - see text!
	float v_ref = 5.30;    	// Maximum value for the analog pin (this can be measured between GND and +5V on arduino)
	float vmin;				// Battery information
	float vset;     		// Battery information
	float vmax;				// Battery information
	float v_tracks = 5.0;   // Track motor max voltage
	float v_turrets = 5.0;  // Turret motor max voltage

Verify connection:
1. Connect the Raspberry Pi and Arduino Nano to power.
2. Open the terminal and run `sudo i2cdetect -y 1`.
3. You should see the I2C address of the Arduino Nano in the output.