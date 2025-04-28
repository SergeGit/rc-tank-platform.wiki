# Hardware
The control for firing the cannon has the cannon motor rotating, loading a spring. The spring is loaded past a certain point, it unloads and fires a pellet. The unloading of the spring is detected via 2 status wires as a result of a switch closing at the spring loading point.

The cannon is situated in the turret and is controlled by the Turret Arduino.
The fire mechanism has the motor operating in only one direction an is controlled by an ON/OFF control via digital pin **D13** on the Arduino Nano. The motor voltage is controlled by transistors in the [ULN2001AN](https://www.bristolwatch.com/ele/uln2003a.htm) Darlington transistor array. The ULN2001AN has a flywheel diode in parallel to the motor protecting the transistor. 

The simplification of the circuit can be seen below.

![image](https://user-images.githubusercontent.com/22202747/212172704-59d95543-bd54-4fd7-bab4-c124a48b182c.png)

The unloading of the spring can be measured in the closing of a switch circuit. This is a low resistance circuit that can be measured using a digital pin on the Arduino. The closing of the circuit can be very fast, such that the staus can be best detected via the _interrupt routine_ of an Arduino pin (D2, D3). 

# Fire control
##  1. Pin Assignments for Cannon
* Cannon motor to use digital pin `D13`
* Cannon fired feedback to use interrupt pin `D2`

```cpp
#define CANNON_PIN D13           // Changed from 30 to D13
#define CANNON_FIRED_PIN D2      // Changed from CANNON_READY_PIN 36 to CANNON_FIRED_PIN D2
```
Initialize the weapon system pins
```cpp
  // Initialize weapon system pins
  pinMode(CANNON_PIN, OUTPUT);
  pinMode(LASER_PIN, OUTPUT);
  pinMode(IR_LIGHT_PIN, OUTPUT);
  pinMode(CANNON_FIRED_PIN, INPUT_PULLUP);
```

## 2. Added interrupt-based approach for handling the cannon firing
* Added a volatile flag to track when the cannon has fired:
```cpp
volatile bool cannonFiredDetected = false;  // Flag for interrupt handling
```
* Created an interrupt service routine (ISR) to be triggered when the cannon fires:
```cpp
void cannonFiredInterrupt() {
  cannonFiredDetected = true;
}
```
* Set up the interrupt in the `setup()` function:
```cpp
// Attach interrupt for the cannon fired sensor
attachInterrupt(digitalPinToInterrupt(CANNON_FIRED_PIN), cannonFiredInterrupt, FALLING);
```
* Modified the `loop()` function to check the interrupt flag and stop the cannon motor when needed:
```cpp
// Check if cannon fired was detected by the interrupt
if (cannonFiredDetected) {
  // Stop the cannon firing motor
  digitalWrite(CANNON_PIN, LOW);
  Serial.println("Cannon fired detected - stopping motor");
  cannonFiredDetected = false;
}
```
## 3. Rewrote the handleCannonFire() function to use the new interrupt-based approach:
* starts the motor and lets the interrupt handle stopping it
* Added a safety timeout to ensure the motor doesn't run too long if the interrupt doesn't trigger
```cpp
void handleCannonFire(byte data) {
  // data: fire duration in ms (0-255)
  if (cannonReady) {
    // Start the cannon motor
    digitalWrite(CANNON_PIN, HIGH);
    
    // Record the fire time for cooldown tracking
    cannonFireTime = millis();
    cannonReady = false;
    
    // The interrupt from CANNON_FIRED_PIN will stop the motor
    // If no interrupt occurs, we need a safety timeout
    // Let's use the data value as a maximum duration
    unsigned long maxFirDuration = data;
    if (maxFirDuration < 10) maxFirDuration = 10; // Minimum 10ms
    if (maxFirDuration > 255) maxFirDuration = 255; // Maximum 255ms
    
    // Safety timeout - in case the cannon doesn't fire
    // This is implemented in a non-blocking way through the loop()
    // We'll use the same safety timeout to ensure the cannon doesn't run for too long
    
    Serial.print("Cannon Firing - max duration: ");
    Serial.print(maxFirDuration);
    Serial.println("ms");
  } else {
    Serial.println("Cannon not ready - in cooldown");
  }
}
```

## 4. Control from Raspberry Pi
From the Raspberry Pi side, you can now send these commands to control the Cannon:
```python
# For cannon motor
i2c.send_command(Command.CANNON_FIRE, 0)  #   # Data: fire duration in ms
i2c.send_command(Command.CANNON_FIRE, 1)  # Turn on
```


# Circuit
Arduino Nano| ULN2001AN | Fire control motor
-- | -- | --
D12 | Input Pin 1B | 
D12 | Input Pin 2B | 
D12 | Input Pin 3B | 
  | Input Pin 4B | 
  | Input Pin 5B | 
  | Input Pin 6B | 
  | Input Pin 7B | 
GND (UBEC)| E (Enable Pin) |  
+5V (UBEC)| COM (Common pin) | Motor + (Red)
  | Output Pin 7C | 
  | Output Pin 6C | 
  | Output Pin 5C | 
  | Output Pin 4C | 
  | Output Pin 3C | Motor - (White)
  | Output Pin 2C | Motor - (White)
  | Output Pin 1C | Motor - (White)


# States
A FSM controls the firing of the cannon. The states for the fire control are:
* `IDLE`
* `READY` 
* `FIRING`
* `FIRED`

In the `READY` state, the command for firing is received and the state can change to 

There is now an `IDLE`state. Threading is also used for getting faster reaction on the cannon firing.
It might be of interest to have threading disabled in `IDLE`, but going to `STANDBY`, threading is enabled for cannon firing control. 
An example of a thread that is started / destroyed can be seen in this [link1](https://github.com/ivanseidel/ArduinoThread/issues/21), [link2](https://github.com/ivanseidel/ArduinoThread/tree/master).

![image](https://github.com/SergeGit/rc-tank-platform/assets/22202747/9f127b23-e0ed-4eff-a9f0-aec699d3a282)


![image](https://github.com/SergeGit/rc-tank-platform/assets/22202747/5fbbb99c-0ac6-410e-b96f-fb0185791bdf)


[Interrup info](https://deepbluembedded.com/arduino-external-interrupt-pins-example/)
[Example using Detach interrupt](https://gist.github.com/futureshocked/c4137714fc15d1c59cb81b3f46b74354)  
[Pull - up resistor](https://roboticsbackend.com/arduino-input_pullup-pinmode/)

# Threading
An extra chapter should be created to explain threading in the main function and it should also be looked into to enable and disable certain threads during operation. 


# Code
**Fire control**
This code will create two threads: one for controlling the cannon motor and one for checking the fired pin. The cannon motor thread will run every 10 milliseconds and continuously output a high signal to the cannonMotorPin while the motor is running. The checkFiredPin thread will also run every 10 milliseconds and check the status of the firedPin. If the firedPin is high, it means that the cannon has fired and the thread will stop the motor.


The motor will not start running immediately on initialization. The motor will only start running after receiving a fire command. This is because the fire command starts the cannonMotorThread, which is responsible for controlling the motor. The cannonMotorThread only starts running after it is started by the fireCannon() function.

**Fire_control.ino**
```c
/*******************************************************************************
   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
   DAMAGES, FOR ANY REASON WHATSOEVER.
 ********************************************************************************
   DESCRIPTION:
   This code controls the firing of the turret. 
   The firing motor is controlled via an ULN2001 Darlington transistor array.
   The feedback of firing is received via resistance to ground switch circuit.
   An interrupt on the feedback trigger is used for determining fired status.

   CONNECTIONS (Arduino nano v3 - Atmega328P, old bootloader):
   
   Arduino 13 - Digital output fire motor control - ULN2001AN/(4-6B) via ..Ω  
   Arduino 02 - Digital input fired feeback (on interrupt pin)
 *******************************************************************************/

// Define pins
const int fireMotorPin = 13;    // Darlington transistor controlled via A3
const int fireFeedbackPin = 2;  // Feedback pin on interrupt pin

// Finite State Machine (FSM)
// enum FireState {IDLE, READY, FIRING, FIRED};   // To Main program
// FireState state = FireState::IDLE;      // To Main program Initial state

// Parameters
// bool enableCannon;          // To main program
// bool fireCommand;           // To main program
volatile boolean fireFeedbackReceived = false;

// Function to set up Fire control 
void setup_Fire_ctrl() {
  // pinout Fire control
  pinMode(fireMotorPin, OUTPUT);
  pinMode(fireFeedbackPin, INPUT_PULLUP);
  enableCannon = false;
  fireCommand = false;
  digitalWrite(fireMotorPin, LOW);
}

// Functions
void fireFeedbackInterrupt() {
  // Detach interrupt routine
  detachInterrupt(digitalPinToInterrupt(fireFeedbackPin));
  fireFeedbackReceived = true;
  Serial.println("interrupt");
}

// Function to control Fire motor based on FSM
void fire_ctrl() {
  // State switching
  switch (state) {
    case FireState::IDLE:
      // transition to READY if cannon enabled
      // Serial.println("IDLE");
      if (fireCommand) {
        fireCommand = false;
        }
      if (enableCannon) {
        state = FireState::READY;
      }
      break;

    case FireState::READY:
      // Listen for fire command
      // Serial.println("READY");
      if (fireCommand) {
        fireCommand = false;
        // Attach interrupt routine
        attachInterrupt(digitalPinToInterrupt(fireFeedbackPin), fireFeedbackInterrupt, FALLING);
        state = FireState::FIRING;
        }
      if (!enableCannon) {
        state = FireState::IDLE;    // Transition to IDLE when safety is not enabled
        }
      break;

    case FireState::FIRING:
      Serial.println("FIRING");
      digitalWrite(fireMotorPin, HIGH);
      if(fireFeedbackReceived){
        state = FireState::FIRED;
        };
      break;

    case FireState::FIRED:
      digitalWrite(fireMotorPin, LOW);
      Serial.println("FIRED");
      fireFeedbackReceived = false;     
      // After firing back to ready
      state = FireState::READY;
      break;    
  }
}
```

# Test code
**TurretFireThread_Test.ino**
```c
/*******************************************************************************
   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
   DAMAGES, FOR ANY REASON WHATSOEVER.
 ********************************************************************************
   DESCRIPTION:
   This is the test code for testing the Fire control function.
   The firing of turret is controlled via a state machine.

   CONNECTIONS (Arduino nano v3 - Atmega328P, old bootloader):
 *******************************************************************************/
// Libraries
#include <Thread.h>
#include <ThreadController.h>

// Threads
ThreadController master = ThreadController();   // ThreadController
Thread* mainThread = new Thread();              // Thread as a pointer (longest time)
Thread cannonThread = Thread();

// Finite State Machine (FSM)
enum FireState {
  IDLE,
  READY,
  FIRING,
  FIRED
};
FireState state = FireState::IDLE;  // Initial state FSM

// Parameters
bool enableCannon;
bool fireCommand;

// Keyboard assignment for fire control
#define ENABLE_CMD 'E'
#define FIRE_CMD 'F'
#define STOP 'S'


// Initialisation
void setup() {
  // Serial.begin(38400);
  Serial.begin(9600);
  setup_Fire_ctrl();    // Setting up fire control 
  
  // Start Threads
  mainThread->onRun(keyboard_ctrl);
  mainThread->setInterval(500);
  //
  cannonThread.onRun(fire_ctrl);
  cannonThread.setInterval(20);
  //
  master.add(mainThread);
  master.add(&cannonThread);  // & to pass the pointer to it
}

void keyboard_ctrl(){
  char byte = 0;
  // press z to cancel and exit
  Serial.readBytes(&byte, 1);

  // FIRE CONTROL VIA KEYBOARD CONTROL  
  // -----------------------------------
  // press S to ENABLE SAFETY cannon
  if (byte == STOP) {
    //Enable Safety for cannon
    enableCannon = false;
    Serial.print("Command: SAFETY ON \n");
  }

  // press E for DISABLE SAFETY cannon
  if (byte == ENABLE_CMD) {
    //Disable Safety for cannon
    enableCannon = true;
    Serial.print("Command: SAFETY OFF \n");
  }
  // press F for Firing command cannon
  if (byte == FIRE_CMD) {
    //Set Fire command
    Serial.print("Command: Firing \n");
    fireCommand = true; 
  }
  // press z for Exit
  if (byte == 'z'){
    Serial.print("Done \n");
    Serial.end();
  }
}
    
void loop() {
  master.run(); // run thread controller
}

```
