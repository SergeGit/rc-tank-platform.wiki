# TODO
- [x] Principle of operation Opto-coupler
- [ ] Shave the print board and mount (DI2 can be used as Arduino pin)
- [ ] Calibration point to digital input
- [ ] Reference frame in degrees for turret rotation
- [ ] Auto calibration
 
# Links
- [Youtube pin configurations explained](https://www.youtube.com/watch?v=a55EwMSIy2w)
- [detachInterrupt with a rotary encoder](https://gist.github.com/futureshocked/c4137714fc15d1c59cb81b3f46b74354)
- [Rotary encoder interrupt](https://deepbluembedded.com/arduino-interrupts-tutorial-examples/)
- [Optical rotary encoder schematic](https://www.electroschematics.com/arduino-optical-position-rotary-encoder/)
- [Arduino sketch for Epson optical encoder](https://bchtechnologies.com/blog/arduino-sketch-for-epson-deip91-optical-encoder)
- [best steps on how to make an incremental optical encoder](https://forum.arduino.cc/t/how-to-make-an-incremental-optical-encoder-with-2-phases-cheaply/889652/22)
https://forum.arduino.cc/t/using-a-canon-printer-incremental-encoder-datasheet/1112039/5
https://bchtechnologies.com/blog/program-arduino-optical-encoder/
https://forum.arduino.cc/t/optical-encoder-printer/355575/5
https://deepbluembedded.com/arduino-motor-encoder-optical-encoder-interfacing/
https://electricdiylab.com/how-to-connect-optical-rotary-encoder-with-arduino/
https://docs.rs-online.com/8ba3/A700000007077627.pdf
https://www.youtube.com/watch?v=yYwi9l0GF-w  
https://rits.el-be.eu/faq/faqdetail.php?ond=DMX&hfst=Communicatie&link=412  
[Mouse sensor](https://www.instructables.com/low-cost-air-flow-sensor/)

https://www.electroschematics.com/arduino-optical-position-rotary-encoder/  
https://forum.arduino.cc/t/74hc126d-buffer-ic-with-arduino-uno-3/116601/3  
https://forum.arduino.cc/t/how-to-make-an-incremental-optical-encoder-with-2-phases-cheaply/889652/6  

[Motor rotation code](https://forum.arduino.cc/t/dc-motor-with-enconder/1175365/10)
[Encoder example rpm calculation](https://forum.arduino.cc/t/dc-motor-with-enconder/1175365/10)



- [Stepper motor emulator](https://circuitcellar.com/research-design-hub/projects/stepper-motor-emulator-part-1/) [link](https://github.com/misan/dcservo/blob/master/README.md)
- [Arduino PID control](http://brettbeauregard.com/blog/2011/04/improving-the-beginners-pid-introduction/)


Arduino help
- [Printer encoder help](https://forum.arduino.cc/t/printer-encoder-pinout-help/1077394/18)
- [Circuitsonline](https://www.circuitsonline.net/forum/view/128764)
- [Datasheet avago](https://pdf1.alldatasheet.com/datasheet-pdf/view/164530/HP/HEDS-9710.html)
- [Datasheet Omron](https://docs.rs-online.com/8ba3/A700000007077627.pdf)
- [Encoder Arduino](https://forum.arduino.cc/t/connecting-printers-encoder-to-arduino-leonardo/696484/2)

Agilent optical encoders
- [Homemade Digital Readout (DRO)](http://mckgyver.pbworks.com/w/page/20654145/DRO)

Speed up encoder ISR
- [High resolution encoder](https://forum.arduino.cc/t/optical-encoder-issues-high-resolution-encoder/17762/3)


# Turret rotation measurement
The rotation of the turret as it is being driven by the Turret Rotation motor is measured via an incremental encoder. 

The encoder measurement on the turret makes use of a slotted _Photo Interrupter_ module with an IR LED and a Photo Transistor mounted facing each other enclosed in plastic. The Photo Interrupter can detect when an object passes between these two components. 

The wiring of the Photo Interrupter has the IR LED fed with +5V limited with 330Ω resistance. This results in an 8mA current. The transistor is set with a Pull-Up resistor. The 47KΩ pullup resistor (and +5V) can be replaced with the internal pullup on a digital pin. 
In this configuration the digital pin measures: 
* BLOCKED == HIGH
* UNBLOCKED == LOW  
 
The detection of the change of state on the digital pin is done using the interrupt service routine on an interrupt pin of the Arduino. 

![image](https://github.com/SergeGit/rc-tank-platform/assets/22202747/32637456-cf58-4625-9a07-5de95dc9d491)  

The encoder measures the teeth on the turret ring as it rotates. The direction of the rotation in combination with the number of teeth measured are used for calculating the degrees of rotation of the turret. 

A calibration point pointing to turret 0&deg; direction results in initial point for the incremental encoder measurement. The calibration can be done at the startup of the Tank or update the position automatically when passing the calibration position. 


# Code
**Encoder_config.ino**
```c
/*******************************************************************************
   THIS SOFTWARE IS PROVIDED IN AN "AS IS" CONDITION. NO WARRANTY AND SUPPORT
   IS APPLICABLE TO THIS SOFTWARE IN ANY FORM. CYTRON TECHNOLOGIES SHALL NOT,
   IN ANY CIRCUMSTANCES, BE LIABLE FOR SPECIAL, INCIDENTAL OR CONSEQUENTIAL
   DAMAGES, FOR ANY REASON WHATSOEVER.
 ********************************************************************************
   DESCRIPTION:
   The code sets up the optical encoder measurement to measure the rotation position
   of the turret. The measurements is achieved via an interrupt pin.

   CONNECTIONS (Arduino nano v3 - Atmega328P, old bootloader):

   Arduino D2   - Optical encoder (interrupt)
   Arduino D8   - Reset
 *******************************************************************************/

// Define pins

void encoder_config() {
  // Initialization of Light_ctrl 

  // pinout encoder
  pinMode(encoderPin, INPUT_PULLUP);   // Set the LED pin as an output
  pinMode(clearPin, INPUT);    // Set the LED pin as an output

  // encoder pin on interrupt 0 (pin 2)
  attachInterrupt(0, doEncoder, RISING);
}

// Interrupt on A changing state
void doEncoder(){
  // Test transition
  // Adjust counter + if A leads B
  encoderPos += 1;
}
```

# Test code
**Encoder_Tets.ino**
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
// Libraries

// Threads

// Pin assignment
const int encoderPin = 2;    // Encoder pin on D2 with interrupt
const int clearPin = 8;      // Reset of encoder position on D8


// Finite State Machine (FSM)

// Parameters
volatile unsigned int encoderPos = 0;
unsigned int lastReportedPos = 1;

// Keyboard assignment for light control

// Initialisation
void setup() {
  encoder_config();

  Serial.begin(9600);
}

void loop() {
  if (lastReportedPos != encoderPos) {
    Serial.print("Index:");
    Serial.print(encoderPos, DEC);
    Serial.println();
    lastReportedPos = encoderPos;
  }
  if (digitalRead(clearPin) == HIGH) {
    encoderPos = 0;
  }  
}
```