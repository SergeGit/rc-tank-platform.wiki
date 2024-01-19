# Tank track setup
  * Track motors (2x DC motors)
  * 2-channel motor driver Cytron MDD3A

# Code
**Track_control.ino**
```c
/*******************************************************************************
   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
   DAMAGES, FOR ANY REASON WHATSOEVER.
 ********************************************************************************
   DESCRIPTION:
   This example shows how to drive 2 track motors using 4 PWM pins (2 for each motor)
   with the 2-channel motor driver Cytron MDD3A. The track speed input is received 
   in the x & y direction of for range [-100, 100] . These are converted to PWM pulses
   in the range of [-255,255], with 255 the full battery voltage range. 
   The track_SpeedThreshold can limit the overvoltage of the motor.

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
const int track_deadzone = 20;      // Deadzone for control input of -20 and 20 is stop
//int track_SpeedThreshold = 100;   // PWM range 0-255 battery to motor voltage. Track motor voltage 4V Max

// Function to control the track speed based on input either via joystick or i2c
void Trackspeed_ctrl(int joystickX, int joystickY) {
  // Convert i2c input to PWM value (-255 to 255)
  joystickY = track_pulseToPWM(-joystickY); //motorspeed is inverse
  joystickX = track_pulseToPWM(joystickX);  //left right :: -100 to 100

  // Mix for arcade drive
  int trackSpeedLeft = joystickY + joystickX;
  int trackSpeedRight = joystickY - joystickX;

  // Drive motor (left track / right track)
  trackdrive(trackSpeedLeft, trackSpeedRight);
}


// Function to drive the track motors with specified speeds
void trackdrive(int speed_a, int speed_b) {

  // Limit speed between -255 and 255
  speed_a = constrain(speed_a, -(track_SpeedThreshold), track_SpeedThreshold);
  speed_b = constrain(speed_b, -(track_SpeedThreshold), track_SpeedThreshold);


  // Set speed to Track motors
  TrackMotorL.setSpeed(-speed_a); //left motor wired in inverse
  TrackMotorR.setSpeed(speed_b);

  // Print output speeds of track
  Serial.print("Track L: ");
  Serial.println(speed_a);

  Serial.print("Track R: ");
  Serial.println(speed_b);
}


// Convert controller input pulse value [-100,100] to motor PWM value [-255
int track_pulseToPWM(int pulse) {

  // Map value from controller input range to Motor speed range
  pulse = map(pulse, -100, 100, track_SpeedThreshold * -1, track_SpeedThreshold);
  // In case controller input exceeds max range, speed range is to be limited to min/max of speeds
  pulse = constrain(pulse, track_SpeedThreshold * -1, track_SpeedThreshold);

  // Low speeds in deadzone should be seen as stop for the motor
  if ( abs(pulse) <= track_deadzone ) {
    pulse = 0;
  }

  return pulse;
}
```
