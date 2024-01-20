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
const int track_deadzone = 20;      // Deadzone for joystick control input of [-20 to 20]
//int track_SpeedThreshold = 100;   // PWM range 0-255 to full battery voltage. Track motor has max voltage = 4V

// Function to calculate the track PWM speed based on input via joystick/i2c
void Trackspeed_ctrl(int joystickX, int joystickY) {

  // Convert i2c pulse input to track PWM value (-255 to 255)
  joystickY = track_pulseToPWM(-joystickY); //motorspeed is inverse
  joystickX = track_pulseToPWM(joystickX);  //left right :: -100 to 100

  // Mix for arcade drive
  int trackPWMLeft = joystickY + joystickX;
  int trackPWMRight = joystickY - joystickX;

  // Drive motor (left track / right track)
  trackdrive(trackPWMLeft, trackSpeedRight);
}


// Function to drive the track motors with speed input as PWM signal
void trackdrive(int speed_a, int speed_b) {

  // Limit PWM speed to MIN/MAX motor voltage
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


// Convert controller input pulse value [-100,100] to motor PWM value [-255,255]
int track_pulseToPWM(int pulse) {

  // Map value from controller input range to Motor speed range
  pulse = map(pulse, -100, 100, track_SpeedThreshold * -1, track_SpeedThreshold);

  // Low speeds in deadzone should be seen as stop for the motor
  if ( abs(pulse) <= track_deadzone ) {
    pulse = 0;
  }

  return pulse;
}
```

## Test code
**Test_main.ino**
```c
/*******************************************************************************
   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
   DAMAGES, FOR ANY REASON WHATSOEVER.
 ********************************************************************************
   DESCRIPTION:
   This is the test code for testing the Track control function.
   The function shows how to set up track control and use the function

   CONNECTIONS (Arduino nano v3 - Atmega328P, old bootloader):
 *******************************************************************************/

// RC tank control via keyboard
// Copyright:  Serge Bluf
// Jan. 10, 2023
// This code is allowed to be altered and used
// for non-profit purposes by hobbyists and is
// intended to remain free for all to share.

// Keyboard WASD movement for track control
#define TRACK_FORWARD 'w'
#define TRACK_REVERSE 'x'
#define TRACK_STOP 's'
#define TRACK_ROTATE_LEFT 'a'
#define TRACK_ROTATE_RIGHT 'd'
#define TRACK_FWDRIGHT 'e'
#define TRACK_FWDLEFT 'q'

// Parameters
int track_SpeedThreshold = 100;    // PMW_max = 255 * (Vmotor_max/Vbat) = 255*(4V/10.2V)

// Initialisation
void setup() {
  Serial.begin(9600);

  setup_Track_ctrl();               // Setting up motor control MDD3A for Tracks 
  track_Speedthreshold = 100;       // Set calculated value speed threshold if battery voltage is known!

}

void loop() {
  char byte = 0;
  // press q to cancel and exit
  while (byte != 'z') {
    Serial.readBytes(&byte, 1);
    
    BatteryCheck();     //Check battery 

    // press s stop Track
    if (byte == TRACK_STOP) {

      //Set Track speed
      Serial.print("Track full stop \n");
      Trackspeed_ctrl(0, 0);
      byte = 0;
    }

    // press w to move Track forward
    if (byte == TRACK_FORWARD) {

      //Set Track speed
      Serial.print("Track full forward \n");
      Trackspeed_ctrl(0, -100);
      byte = 0;
    }

    // press s to move Track in reverse
    if (byte == TRACK_REVERSE) {

      //Set Track speed
      Serial.print("Track full reverse \n");
      Trackspeed_ctrl(0, 100);
      byte = 0;
    }

    // press a to rotate Track left on the spot
    if (byte == TRACK_ROTATE_LEFT) {

      //Set Track speed
      Serial.print("Track rotate left \n");
      Trackspeed_ctrl(-100, 0);
      byte = 0;
    }

    // press d to rotate Track right on the spot
    if (byte == TRACK_ROTATE_RIGHT) {

      //Set Track speed
      Serial.print("Track rotate right \n");
      Trackspeed_ctrl(100, 0);
      byte = 0;
    }

    // press e to move Track FWD & right
    if (byte == TRACK_FWDRIGHT) {

      //Set Track speed
      Serial.print("Track move forward + right \n");
      Trackspeed_ctrl(50, -50);
      byte = 0;
    }

    // press q to move Track FWD & left
    if (byte == TRACK_FWDRIGHT) {

      //Set Track speed
      Serial.print("Track move forward + left \n");
      Trackspeed_ctrl(-50, -50);
      byte = 0;
    }

    // press 5 to stop turret
    if (byte == TURRET_STOP) {

      //Set Turret speed
      Serial.print("Turret stop \n");
      turretSpd_ctrl(0, 0);
      byte = 0;
    }

    // press 4 to move turret left
    if (byte == TURRET_LEFT) {

      //Set Turret speed
      Serial.print("Turret move left \n");
      turretSpd_ctrl(-100, 0);
      byte = 0;
    }

    // press 6 to move turret right
    if (byte == TURRET_RIGHT) {

      //Set Turret speed
      Serial.print("Turret move right \n");
      turretSpd_ctrl(100, 0);
      byte = 0;
    }

    // press 8 to move turret up
    if (byte == TURRET_DOWN) {

      //Set Turret speed
      Serial.print("Turret move DOWN \n");
      turretSpd_ctrl(0, -100);
      byte = 0;
    }

    // press 2 to move turret up
    if (byte == TURRET_UP) {

      //Set Turret speed
      Serial.print("Turret move UP \n");
      turretSpd_ctrl(0, 100);
      byte = 0;
    }

  }

  Serial.print("Done \n");
  Serial.end();
}
```
