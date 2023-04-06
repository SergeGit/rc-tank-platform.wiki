	/*******************************************************************************
	   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
	   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
	   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
	   DAMAGES, FOR ANY REASON WHATSOEVER.
	 ********************************************************************************
	   DESCRIPTION:
	   This example shows how to drive 2 motors using 2 PWM pins (2 for each motor) and
	   4 digital inputs with the L293D motor driver .

	   CONNECTIONS (Arduino nano v3 - Atmega328P, old bootloader):

	   Arduino D5   - L293D (enA)
	   Arduino D2   - L293D (in1)
	   Arduino D4   - L293D (in2)
	   Arduino D6   - L293D (enB)
	   Arduino D7   - L293D (in3)
	   Arduino D8   - L293D (in4)
	 *******************************************************************************/

	// Configure the motor drive for driving the Turret DC motors
	// Motor A - Turret rotation connections
	const int enA = 5;
	const int in1 = 2;
	const int in2 = 4;
	// Motor B - Turret elevation connections
	const int enB = 6;
	const int in3 = 7;
	const int in4 = 8;

	// Parameters
	const int turret_deadzone = 20;       // Deadzone for control input of -20 and 20 is stop
	int turret_SpeedThreshold = 255;      // The motor voltage is 4V max controlled from a 5V regulated voltage output

	void setup_Turret_ctrl() {
	  // Set all the motor control pins to outputs
	  pinMode(enA, OUTPUT);
	  pinMode(enB, OUTPUT);
	  pinMode(in1, OUTPUT);
	  pinMode(in2, OUTPUT);
	  pinMode(in3, OUTPUT);
	  pinMode(in4, OUTPUT);

	  // Turn off motors - Initial state
	  digitalWrite(in1, LOW);
	  digitalWrite(in2, LOW);
	  digitalWrite(in3, LOW);
	  digitalWrite(in4, LOW);
	}


	void turretSpd_ctrl(int x, int y) {
	  // Convert to PWM value (-255 to 255)
	  y = turret_pulseToPWM(-y);  //motorspeed is inverse
	  x = turret_pulseToPWM(x);   //left right :: -100 - 100

	  // Turret motor (Rotation / elevation)
	  turretDrive(x, y);
	}


	void turretDrive(int speed_x, int speed_y) {

	  // Limit speed between -255 and 255
	  speed_x = constrain(speed_x, -turret_SpeedThreshold, turret_SpeedThreshold);
	  speed_y = constrain(speed_y, -turret_SpeedThreshold, turret_SpeedThreshold);
	  Serial.print("speed x = "); Serial.print(speed_x); Serial.print("speed y = "); Serial.print(speed_y);

	  // Set direction for Turret rotation
	  if ( speed_x == 0 ) {
		digitalWrite(in1, LOW);
		digitalWrite(in2, LOW);
		  Serial.println("Rotate turret - stop ");
	  } else if ( speed_x > 0 ) {
		digitalWrite(in1, HIGH);
		digitalWrite(in2, LOW);
		  Serial.println("Rotate turret - right");
	  } else {
		digitalWrite(in1, LOW);
		digitalWrite(in2, HIGH);
		  Serial.println("Rotate turret - left");
	  }

	  // Set direction for Turret elevation
	  if ( speed_y == 0 ) {
		digitalWrite(in3, LOW);
		digitalWrite(in4, LOW);
		  Serial.println("Elevate turret - stop ");
	  } else if ( speed_y > 0 ) {
		digitalWrite(in3, LOW);
		digitalWrite(in4, HIGH);
		  Serial.println("Elevate turret - up ");
	  } else {
		digitalWrite(in3, HIGH);
		digitalWrite(in4, LOW);
		  Serial.println("Elevate turret - down ");
	  }

	  // Set speed Turret rotate & elevate
	  analogWrite(enA, abs(speed_x));
	  analogWrite(enB, abs(speed_y));
	}

	// convert pulse signal to pwm
	int turret_pulseToPWM(int pulse) {

	  // If we're receiving numbers, convert them to motor PWM
	  pulse = map(pulse, -100, 100, turret_SpeedThreshold * -1, turret_SpeedThreshold);
	  pulse = constrain(pulse, turret_SpeedThreshold * -1, turret_SpeedThreshold);

	  // Anything in deadzone should stop the motor
	  if ( abs(pulse) <= turret_deadzone ) {
		pulse = 0;
	  }
	  return pulse;
	}