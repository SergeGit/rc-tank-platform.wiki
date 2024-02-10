# Cannon control
The control for firing the cannon has the cannon motor rotating, loading a spring. The spring is loaded past a certain point, it unloads and fires a pellet. The unloading of the spring is detected via 2 status wires as a result of a switch closing at the spring loading point.

The cannon is situated in the turret and is controlled by the Turret Arduino.
The fire mechanism has the motor operating in only one direction an is controlled by an ON/OFF control via digital pin **D13** on the Arduino Nano. The motor voltage is controlled by transistors in the [ULN2001AN](https://www.bristolwatch.com/ele/uln2003a.htm) Darlington transistor array. The ULN2001AN has a flywheel diode in parallel to the motor protecting the transistor. 

The simplification of the circuit can be seen below.

![image](https://user-images.githubusercontent.com/22202747/212172704-59d95543-bd54-4fd7-bab4-c124a48b182c.png)

The unloading of the spring can be measured in the closing of a switch circuit. This is a low resistance circuit that can be measured using a digital pin on the Arduini. The closing of the circuit can be very fast, such that the staus can be best detected via the _interrupt routine_ of an Arduino pin (D2, D3). 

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

# Fire control status


# Threading
An extra chapter should be created to explain threading in the main function and it should also be looked into to enable and disable certain threads during operation. 

# Code
A FSM controls the firing of the cannon. The states for the fire control are:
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

**Fire control**
This code will create two threads: one for controlling the cannon motor and one for checking the fired pin. The cannon motor thread will run every 10 milliseconds and continuously output a high signal to the cannonMotorPin while the motor is running. The checkFiredPin thread will also run every 10 milliseconds and check the status of the firedPin. If the firedPin is high, it means that the cannon has fired and the thread will stop the motor.


The motor will not start running immediately on initialization. The motor will only start running after receiving a fire command. This is because the fire command starts the cannonMotorThread, which is responsible for controlling the motor. The cannonMotorThread only starts running after it is started by the fireCannon() function.
```diff
    case FireState::READY:
      // Listen for fire command
      // Serial.println("READY");
      if (fireCommand) {
        fireCommand = false;
+        // Attach interrupt routine
+        attachInterrupt(digitalPinToInterrupt(fireFeedbackPin), fireFeedbackInterrupt, FALLING);
        state = FireState::FIRING;
        }
      if (!enableCannon) {
        state = FireState::IDLE;    // Transition to IDLE when safety is not enabled
        }
      break;
```


```c
#include <ArduinoThread.h>

// Define pins
const int cannonMotorPin = 12;
const int fireCommandPin = 2;
const int firedPin = 13;

// Flag to indicate if the cannon has fired
bool hasFired = false;

// Thread for controlling the cannon motor
Thread cannonMotorThread;

void startMotor() {
  digitalWrite(cannonMotorPin, HIGH);
}

void stopMotor() {
  digitalWrite(cannonMotorPin, LOW);
}

void checkFiredPin() {
  if (digitalRead(firedPin) == HIGH) {
    hasFired = true;
    stopMotor();
  }
}

void fireCannon() {
  cannonMotorThread.start(startMotor);
}

void receiveFireCommand() {
  int fireCmd = digitalRead(fireCommandPin);
  if (fireCmd == HIGH) {
    fireCannon();
  }
}

void setup() {
  pinMode(cannonMotorPin, OUTPUT);
  pinMode(fireCommandPin, INPUT);
  pinMode(firedPin, INPUT);

  // Start the threads
  cannonMotorThread.onRun(startMotor);
  cannonMotorThread.setInterval(10);  // Check fired pin every 10 milliseconds

  Serial.begin(9600);
}

void loop() {
  receiveFireCommand();
  checkFiredPin();
}
```






**Threading example**

```c
#include <Arduino.h>
#include <Thread.h>

const int ledPin = 13; // Define the LED pin
const int inputPin = 2; // Define the input pin for enabling/disabling blinking

Thread blinkThread; // Create a thread for blinking
bool blinkEnabled = false; // Variable to control blinking

void blink() {
  while (true) {
    if (blinkEnabled) {
      digitalWrite(ledPin, HIGH); // Turn on the LED
      delay(500); // Wait for 0.5 seconds
      digitalWrite(ledPin, LOW); // Turn off the LED
      delay(500); // Wait for 0.5 seconds
    }
  }
}

void checkInputPin() {
  if (digitalRead(inputPin) == HIGH) {
    blinkEnabled = true; // Enable blinking if input pin is high
  } else {
    blinkEnabled = false; // Disable blinking if input pin is low
  }
}

void setup() {
  pinMode(ledPin, OUTPUT); // Set the LED pin as an output
  pinMode(inputPin, INPUT); // Set the input pin as an input

  blinkThread.start(blink); // Start the blink thread

  attachInterrupt(digitalPinToInterrupt(inputPin), checkInputPin, CHANGE); // Attach an interrupt to detect changes in the input pin
}

void loop() {
  // Other code that does not affect blinking
}
```
