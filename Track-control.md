	/*******************************************************************************
	   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
	   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
	   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
	   DAMAGES, FOR ANY REASON WHATSOEVER.
	 ********************************************************************************
	   DESCRIPTION:
	   This example shows how to drive 2 motors using 4 PWM pins (2 for each motor)
	   with the 2-channel motor driver Cytron MDD3A.

	   CONNECTIONS (Arduino nano v3 - Atmega328P, old bootloader):

	   Arduino D3   - Motor Driver PWM 1A Input
	   Arduino D9   - Motor Driver PWM 1B Input
	   Arduino D10  - Motor Driver PWM 2A Input
	   Arduino D11  - Motor Driver PWM 2B Input
	   Arduino GND  - Motor Driver GND (DI side/Battery-)
	 *******************************************************************************/

	#include "CytronMotorDriver.h"

	// Configure the motor drive for driving the track DC motors
	CytronMD TrackMotorL(PWM_PWM, 3, 9);    // PWM 1A = Pin D3,   PWM 1B = Pin D9
	CytronMD TrackMotorR(PWM_PWM, 10, 11);  // PWM 2A = Pin D10,  PWM 2B = Pin D11

	// Parameters
	const int track_deadzone = 20;  // Deadzone for control input of -20 and 20 is stop
	int track_SpeedThreshold = 100; //255; //87;  // PWM range to battery voltage. Track motor voltage should not exceed 4V Max for a 7,4V (2s) battery (255*400)/(7200)

	void setup_Track_ctrl() {
	  // Initialization of Track_ctrl - is this necessary
	  track_SpeedThreshold = 178;
	}


	void Trackspeed_ctrl(int x, int y) {
	  // Convert to PWM value (-255 to 255)
	  y = track_pulseToPWM(-y); //motorspeed is inverse
	  x = track_pulseToPWM(x);  //left right :: -100 to 100

	  // Mix for arcade drive
	  int left = y + x;
	  int right = y - x;

	  // Drive motor (left track / right track)
	  trackdrive(left, right);
	}


	// Positive for forward, negative for reverse
	void trackdrive(int speed_a, int speed_b) {

	  // Limit speed between -255 and 255
	  speed_a = constrain(speed_a, -(track_SpeedThreshold), track_SpeedThreshold);
	  speed_b = constrain(speed_b, -(track_SpeedThreshold), track_SpeedThreshold);


	  // Set speed to Track motors
	  TrackMotorL.setSpeed(-speed_a); //left motor wired in inverse
	  TrackMotorR.setSpeed(speed_b);

	  Serial.print("Track L: ");
	  Serial.println(speed_a);

	  Serial.print("Track R: ");
	  Serial.println(speed_b);
	}


	// Convert RC pulse value to motor PWM value
	int track_pulseToPWM(int pulse) {

	  // If we're receiving numbers, convert them to motor PWM
	  pulse = map(pulse, -100, 100, track_SpeedThreshold * -1, track_SpeedThreshold);
	  pulse = constrain(pulse, track_SpeedThreshold * -1, track_SpeedThreshold);

	  // Anything in deadzone should stop the motor
	  if ( abs(pulse) <= track_deadzone ) {
		pulse = 0;
	  }

	  return pulse;
	}