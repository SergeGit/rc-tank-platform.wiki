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


# Hardware
Here is how to wire it. The 47KΩ pullup resistor (and +5V) can be replaced with the internal pullup on a digital pin.  
That means IR led should suffice with around 15 mA. 
![image](https://github.com/SergeGit/rc-tank-platform/assets/22202747/32637456-cf58-4625-9a07-5de95dc9d491)  
https://www.electroschematics.com/arduino-optical-position-rotary-encoder/  
https://forum.arduino.cc/t/74hc126d-buffer-ic-with-arduino-uno-3/116601/3  
https://forum.arduino.cc/t/how-to-make-an-incremental-optical-encoder-with-2-phases-cheaply/889652/6  

[Motor rotation code](https://forum.arduino.cc/t/dc-motor-with-enconder/1175365/10)

# Code

[Encoder example rpm calculation](https://forum.arduino.cc/t/dc-motor-with-enconder/1175365/10)
```
Got the encoder working without any circuitry at all. I simply had to remove the pull up resistor code in the encoder examples page for "Tighten up ISRs" example.

The encoder datasheet i mentioned above is the wrong unit, its basically a HEDS-9700.

It provides a 0 Volt Low, 5 Volt High square wave ouptut, so simply putting channel A to Digital I/O 2 and B to 3 works awesome.

With this setup I am getting a resolution of 0.05°!!!!!
```

**Example code**
```c
enum PinAssignments {
encoderPinA = 2,
encoderPinB = 3,
clearButton = 8
};

volatile unsigned int encoderPos = 0;
unsigned int lastReportedPos = 1;

boolean A_set = false;
boolean B_set = false;

void setup() {

pinMode(encoderPinA, INPUT);
pinMode(encoderPinB, INPUT);
pinMode(clearButton, INPUT);
digitalWrite(clearButton, HIGH);

// encoder pin on interrupt 0 (pin 2)
attachInterrupt(0, doEncoderA, CHANGE);
// encoder pin on interrupt 1 (pin 3)
attachInterrupt(1, doEncoderB, CHANGE);

Serial.begin(9600);
}

void loop(){
if (lastReportedPos != encoderPos) {
Serial.print("Index:");
Serial.print(encoderPos, DEC);
Serial.println();
lastReportedPos = encoderPos;
}
if (digitalRead(clearButton) == LOW) {
encoderPos = 0;
}
}

// Interrupt on A changing state
void doEncoderA(){
// Test transition
A_set = digitalRead(encoderPinA) == HIGH;
// and adjust counter + if A leads B
encoderPos += (A_set != B_set) ? +1 : -1;
}

// Interrupt on B changing state
void doEncoderB(){
// Test transition
B_set = digitalRead(encoderPinB) == HIGH;
// and adjust counter + if B follows A
encoderPos += (A_set == B_set) ? +1 : -1;
}
```
