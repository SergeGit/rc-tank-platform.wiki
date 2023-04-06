All the motors on the tank are DC motors. 
Motor control for the following is controlled:
* Track motors
* Turret rotation motor
* Turret elevation motor
* Firing motor


# Track motors
The tracks are driven by two DC motors and are connected through an gearbox such that the upper DC motor (M1) connects to the left track. The lower motor (M2) connects to the right track. 

The motors have a brown and a white wire and the brown wire is facing forward in the connection for both. Up to the speed controller, the DC motors when connected in the same configuration, shall operate in CW and CCW direction. 

The information from the track motors as measured from the Heng Long speed controller saw the motors being loaded as in the table below.
It is expected that the motor nominal voltage have a normal operating voltage of 5V. The battery voltage is 7,2V or 11V.

  | Motor R   (Track R) |   | Motor L   (Track L) |  
-- | -- | -- | -- | --
Full Forward | 4,01 V | FWD | -3,95 V | FWD
Full Backward | -4,01 V | REV | 3,60 V | REV
Full Right | -3,48 V | REV | -3,65 V | FWD
Full Left | 3,52 V | FWD | 3,62 V | REV
Full FWD + R | 0,39 V | FWD | -3,95 V | FWD
Full FWD + L | 3,45 V | FWD | -0,54 V | FWD
Full REV + R | -0,45 V | REV | 4,18 V | REV
Full Rev + L | -4,01 V | REV | 0,49 V | REV

## PWM speed control 
For the control of the Track DC motors, a Dual H-bridge motor driver is used. The speed control of which is controlled via an Arduino Nano via PWM control signals. 

The motor drivers available for controlling these motors are:
* L298N Dual H-Bridge Motor Driver
* MDD3A 3Amp 4-16 V DC Motor Driver


### L298N Dual H-Bridge Motor Driver
Specification:
* Driver: L298N Dual H Bridge DC Motor Driver
* Power Supply: DC 5 V - 35 V
* Peak current: 2 Amp
* Operating current range: 0 ~ 36mA
* Control signal input voltage range :
* Low: -0.3V ≤ Vin ≤ 1.5V.
* High: 2.3V ≤ Vin ≤ Vss.
* Enable signal input voltage range :
* Low: -0.3 ≤ Vin ≤ 1.5V (control signal is invalid).
* High: 2.3V ≤ Vin ≤ Vss (control signal active).
* Maximum power consumption: 20W (when the temperature T = 75 ℃).
* Storage temperature: -25 ℃ ~ +130 ℃.
* On-board +5V regulated Output supply (supply to controller board i.e. Arduino).
* Size: 3.4cm x 4.3cm x 2.7cm 

### MDD3A Cytron 3Amp 4-16 V DC Motor Driver (2 Channels)
Specification:

![MDD3](https://user-images.githubusercontent.com/22202747/211113358-86738d5a-50f2-47d3-9f8e-69dead46222b.png)

[Link - Cytron website specs](https://www.cytron.io/p-3amp-4v-16v-dc-motor-driver-2-channels)

## Motor driver wiring configuration
The selected motor driver is the MDD3 3Amp 4-16 V DC Motor Driver as the current output is not limiting the Track DC motors. 
The battery voltage is higher than the track motor voltage. Through PWM control care should be taken that the maximum speed should not exceed an RMS voltage of 5V max. 

The wiring of the Arduino to the MDD3A, and the track motors and battery consists of:
Arduino Nano | MDD3A | DC Motor 
-- | -- | -- 
D3 (PWM 490.20 Hz) | Pin M1A | black
D9 (PWM 490.20 Hz) | Pin M1B | white
Not Used | 5V_out |
GND (4) | GND | GND vbat
D10 (PWM 490.20 Hz) | Pin M2A | grey
D11 (PWM 490.20 Hz) | Pin M2B | purple
  | Terminal M1A | Motor 1, brown (Left track)
  | Terminal M1B | Motor 1, white (Left track)
  | Terminal VB+ |
  | Terminal VB- |
  | Terminal M2A | Motor 2, brown (Right track) 
  | Terminal M2B | Motor 2, white (Right track)

![image](https://user-images.githubusercontent.com/22202747/211398922-b6fca834-7a04-43ea-a11f-77e7528c6d20.png)

# Turret motors
For controlling the turret rotation and elevation motors, the L293D motor driver IC is used.
The [L293D](https://lastminuteengineers.com/l293d-dc-motor-arduino-tutorial/) uses 2 PWM used and 4 digital pins for the movement of the motors. 

|Specification L293D | |
-- | --
Motor output voltage | 4.5V – 36V
Logic input voltage | 5V
Output Current per channel | 600mA
Peak Output Current per Channel | 1.2A

![image](https://user-images.githubusercontent.com/22202747/211421297-2d1ca7a4-1d4f-4864-af6b-2fa2980bbef2.png)

Powering the L293D has two power input pins. Vs (+5V) for the control, VSS (battery voltage) for controlling the motors. The output voltage to the motor has a voltage drop of around 1.4 - 1.8V (2.6V max) to the battery voltage. 

![image](https://user-images.githubusercontent.com/22202747/212164247-78d5acf2-d55b-4da9-adc5-36ff5aa71952.png)


The wiring of the Arduino to the L293D driver, and the track motors and battery consists of:
Arduino Nano | L293D| Turret rotation | Turret elevation
-- | -- | -- | --
D5 (PWM ..Hz) | Pin 1 (ENA) | |  
D2  | Pin 2 (IN1) | |  
  | Pin 3 (OUT1) | Motor+ (rd) | 
GND (Batt)| Pin 4 (GND) | | 
  | Pin 5 (GND) | |  
  | Pin 6 (OUT2) | Motor- (wh) |  
D4 | Pin 7 (In2) |   |  
VoltBatt | Pin 8 (VCC2) |   |  
D6 (PWM ..Hz) | Pin 9 (ENB) | |  
D7  | Pin 10 (IN3) | |  
  | Pin 11 (OUT3) | | Motor+ (Bl)  
  | Pin 12 (GND) | |  
GND (UBEC) | Pin 13 (GND) | |  
  | Pin 14 (OUT4) | | Motor- (Rd)  
D8 | Pin 15 (In4) |   |  
+5V (UBEC)| Pin 16 (VCC1) |   |  

The pinout is according to:

![image](https://user-images.githubusercontent.com/22202747/215340251-50d14dcd-d917-43ec-963a-72a3017cb431.png)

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

The Firing control status can be measured via a low resistance circuit via **D13** (INPUT_PULLUP) to GND. The Fire status connects one side to pin D13 and the other side to  GND.