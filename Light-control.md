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