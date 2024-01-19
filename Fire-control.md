# Fire control motor
The fire control motor operates by loading a spring by its rotation in one direction. At the moment the spring is loaded past a certain point, it unloads and fires a pellet. The unloading of the spring is detected via 2 status wires as a result of a switch closing at the spring loading point.

The fire control has the motor operating in only one direction an is controlled by an ON/OFF control via digital pin **D12** on the Arduino Nano. The motor voltage is controlled by transistors in the ULN2001AN Darlington transistor array. The ULN2001AN has a flywheel diode in parallel to the motor protect the transistor. 

The simplification of the circuit can be seen below.

![image](https://user-images.githubusercontent.com/22202747/212172704-59d95543-bd54-4fd7-bab4-c124a48b182c.png)

[- link](https://www.bristolwatch.com/ele/uln2003a.htm)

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
The Firing control status can be measured via a low resistance circuit via **D13** (INPUT_PULLUP) to GND. The Fire status connects one side to pin D13 and the other side to  GND.

# Code
**Threading example**

```cpp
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
