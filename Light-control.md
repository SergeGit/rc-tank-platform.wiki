# ToDO
Threading

* [Arduino Threading](https://www.arduino.cc/reference/en/libraries/arduinothread/)
* [Blinking in back](https://forum.arduino.cc/t/blinking-led-in-background/454457/2)

## Lights
  * Front lights (white leds)
  * Back lights (red leds)


# Tank lights
Voltage drop of LEDs

![image](https://user-images.githubusercontent.com/22202747/215617061-5665f7fe-0944-425a-a9c8-fb55396f8427.png)

## Rear light (brakes)
The red lights on the tank are 4 in total. These are connected via a red and yellow wire.

the red wire is connected to the LED anode (+)
the yellow wire is connected to the LED cathode (-)

The voltage drop over the LEDS is 1.84 volts
The driving voltage tested is 5V and a 330 Ohm resistor with good result. The current draw is (4.77V - 1.84V)/330Ohm = 8.9 mA.

**TODO**
It should be checked if these LEDs operate in parallel or in series. The current draw is relatively low for 4 LED, suggesting these are in parallel. These would then operate on a fraction of the current draw.
* check if LEDs operate in parallel

## Front light 
The white lights on the tank are 2 in total. These are connected via a red and black wire.

the red wire is connected to the LED anode (+)
the black wire is connected to the LED cathode (-)

The voltage drop over the white LEDS is 2.725 volts
The driving voltage tested is 5V and a 330 Ohm resistor with mediocre result. The current draw is (4.77V - 2.72V)/330Ohm = 6.2 mA. 

**TODO**
* check if LEDs operate in parallel
* decrease resistor for white LEDs to 220Ohm (--> 10mA) 

# Light control
The following scenarios can be thought of for controlling the lights:
* Turn on lights / turn off lights
* Turn on blinking / turn off lights
* Blink during initialization no faults
* Blink SOS if fault (Main battery low / other fault)

[Blink without delay](https://docs.arduino.cc/built-in-examples/digital/BlinkWithoutDelay)

[State machine for led control](https://www.teachmemicro.com/arduino-state-machine-tutorial/)

# Code
**Light_control.ino**
```c
/*******************************************************************************
   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
   DAMAGES, FOR ANY REASON WHATSOEVER.
 ********************************************************************************
   DESCRIPTION:
   The code controls the front and the rear lights in the hull of the tank. The front lights are
   white LEDs, and the rear lights are red LEDs. The LEDs are separately controlled by 
   two Arduino digital outputs (A2, A7) switching on the CTRL supply (+5V) via the ULN2001AN to the 
   LEDs. The different modes for the lights are: OFF, ON, BLINK. The OFF and ON can be done separately 
   for the front- and rear lights. The blinking function has the front and rear lights operating simultaneously.
   The blinking should not interrupt the rest of the loop and is taken into a threading function. 

   CONNECTIONS (Arduino nano v3 - Atmega328P, old bootloader):

   Arduino A2   - Front lights (white)
   Arduino A7   - Rear lights (red)
 *******************************************************************************/

#include <Arduino.h>
#include <Thread.h>

// Define pins
const int frontLightPin = A2;     // Front LEDs connected on A2
const int rearLightPin = A7;      // Rear LEDs connected on A7

// Parameters
Thread blinkThread;               // Create a thread for blinking
bool blinkCmd = false;            // Variable to control blinking

void setup_Light_ctrl() {
  // Initialization of Light_ctrl 

  // pinout light control
  pinMode(frontLightPin, OUTPUT);   // Set the LED pin as an output
  pinMode(rearLightPin, OUTPUT);    // Set the LED pin as an output

  // Start blink/light thread
  blinkThread.start(blink); // Start the blink thread
}


// Function to calculate the track PWM speed based on input via joystick/i2c
void blink() {
  while (true) {
    if (blinkCmd) {
      digitalWrite(frontLightPin, HIGH);   // Turn on Front lights
      digitalWrite(rearLightPin, HIGH);    // Turn on Rear lights
      delay(500); // Wait for 0.5 seconds
      digitalWrite(frontLightPin, LOW);   // Turn on Front lights
      digitalWrite(rearLightPin, LOW);    // Turn on Rear lights
      delay(500); // Wait for 0.5 seconds
    }
  }
}
```
# Test code
**Test_main.ino**
```c
/*******************************************************************************
   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
   DAMAGES, FOR ANY REASON WHATSOEVER.
 ********************************************************************************
   DESCRIPTION:
   This is the test code for testing the light control function.
   The function shows how to set up light control and use the functions for 
   turning separately the front and rear lights On/OFF. And the blinking function. 
   

   CONNECTIONS (Arduino nano v3 - Atmega328P, old bootloader):
 *******************************************************************************/

// Keyboard WASD movement for track control
#define BLINK_ON '1'
#define BLINK_OFF '2'
#define FRONT_LIGHTS_ON '3'
#define FRONT_LIGHTS_OFF '4'
#define REAR_LIGHTS_ON '5'
#define REAR_LIGHTS_OFF '6'
#define LIGHTS_OFF '0'

// Initialisation
void setup() {
  Serial.begin(9600);

  setup_Light_ctrl();             // Setting up light control 
}

void loop() {
  char byte = 0;
  // press q to cancel and exit
  while (byte != 'z') {
    Serial.readBytes(&byte, 1);

    // TRACK MOVEMENT VIA KEYBOARD CONTROL  
    // -----------------------------------
    // press 1 start Blinking
    if (byte == BLINK_ON) {
      //Set Blink On
      Serial.print("Front & rear - Start blinking \n");
      blinkCmd = true;
      frontLedOn = false;
      rearLedOn = false;
    }

    // press 2 to stop Blinking
    if (byte == BLINK_OFF) {
      //Set Blink Off
      Serial.print("Front & rear - Stop blinking \n");
      blinkCmd = false;
    }

    // press 3 Front light On
    if (byte == FRONT_LIGHTS_ON) {
      //Set Front Led On
      Serial.print("Front - Light On \n");
      blinkCmd = false;
      frontLedOn = true;
    }

    // press 4 Front light Off
    if (byte == FRONT_LIGHTS_OFF) {
      //Set Front Led Off
      Serial.print("Front - Light Off \n");
      blinkCmd = false;
      frontLedOn = false;
    }

    // press 5 Rear light On
    if (byte == REAR_LIGHTS_ON) {
      //Set Rear Led On
      Serial.print("Rear - Light On \n");
      blinkCmd = false;
      rearLedOn = true;
    }

    // press 6 Rear light Off
    if (byte == REAR_LIGHTS_OFF) {
      //Set Rear Led Off
      Serial.print("Rear - Light Off \n");
      blinkCmd = false;
      rearLedOn = false;
    }

    // press 0 Lights Off
    if (byte == LIGHTS_OFF) {
      //Set Leds Off
      Serial.print("Lights Off \n");
      blinkCmd = false;
      frontLedOn = false;
      rearLedOn = false;
    }

  }
  Serial.print("Done \n");
  Serial.end();
}
```



```c
#include <Arduino.h>
#include <Thread.h>

const int ledPin = 13; // Define the LED pin

Thread blinkThread; // Create a thread for blinking
bool blinkCmd = false; // Variable to control blinking

void blink() {
  while (true) {
    if (blinkCmd) {
      digitalWrite(ledPin, HIGH); // Turn on the LED
      delay(500); // Wait for 0.5 seconds
      digitalWrite(ledPin, LOW); // Turn off the LED
      delay(500); // Wait for 0.5 seconds
    }
  }
}

void setup() {
  pinMode(ledPin, OUTPUT); // Set the LED pin as an output

  blinkThread.start(blink); // Start the blink thread
}

void loop() {
  // Your code here

  // Set blinkCmd to true or false based on your conditions
  // For example, to enable blinking:
  blinkCmd = true;

  // To disable blinking:
  // blinkCmd = false;

  // Other code that does not affect blinking
}

```