# Hull
The hull of the tank houses the:

## Battery control circuit
The circuitry consists of:
  * Main battery (11.1V LiPo)
  * Backup battery (7.2V NiMh)
  * Battery voltage measurement  
  * Battery protection circuit
  * Battery selection circuit

These are all connected to the battery control circuit board. 

## Control supply circuit
The control supply circuit consists of:
  * Battery Elimination circuit (UBEC)

The control supply circuitry generates a stable control supply voltage of +5V from the batteries for the different controllers and the LV components.
The battery supply can be either from the main battery or the backup battery as long as the battery voltage is > 6V.  

## Power control circuit
The power control circuitry has the function to control the different movements and lights in the tank. It does this by controlling the battery voltage and the control voltage to the different applications. The components consist of:
 * Arduino Nano (hardware controller)
 * L293D motor drivers (Turret rotation and elevation)
 * ULN2001 Darlington transistor array (Motor fire control)

## Tank track setup
  * Track motors (2x DC motors)
  * 2-channel motor driver Cytron MDD3A

## Turret rotation setup
  * Turret rotation motor

## Lights
  * Front lights (white leds)
  * Back lights (red leds)

# Turret
The turret can rotate independently from the Hull. The wiring of the control and power signals are routed via a slip ring to allow 360 degrees of rotation.
The turret has the following components:
* Raspberry pi 3
* Camera + mount of computer vision
* Laser indicator
* Control circuit extension board
* Turret elevation motor 
* Fire control motor
* (Standby battery)

# Slip ring
The slip ring is of type _Sleepring met flens - 22mm diameter, 12 draden, max 240V @ 2A_.
The following connections are foreseen:

Wire no. / color | Function | Note | Location
-- | -- | -- | -- |
1 | +5V |  | Distribution board +5V
2 | GND |  | Distribution board GND
3 | Turret elevation + | Driver out1 | Distribution board - Turret motor
4 | Turret elevation - | Driver out2 | Distribution board - Turret motor
5 | ~Fire Ctrl +~ | ~Control supply (Can be left out!)~ | -- (Arduino A6)
6 | Fire Ctrl - | Control GND (cannot be left out) | Distribution board - Fire control
7 | Fire status (- GND) | | Arduino D13
8 | External connection + | Possibly GPS module | --
9 | External connection - | Possibly GPS module | --
10 | Laser led (- GND) | - | Arduino A3
11 | Raspi-Arduino link + | I<sup>2</sup>C SDL | Arduino A4
12 | Raspi-Arduino link - | I<sup>2</sup>C SDA | Arduino A5

**Slip ring**

Wire no. / color | Function | Note | Location
-- | -- | -- | -- |
1/rood (1) | Supply |  | Distribution board +5V
2/wit (1) | Supply |  | Distribution board GND
3/bruin (2) | Turret elevation | Direct | Out1- Turret motor Rd
4/geel (2) | Turret elevation | Direct | Out2 - Turret motor Bl
5/l_blauw (2) | Spare | - | 
6/grijs (2) | Spare | - | 
7/bruin (3) | Fire ctrl | ULN2001AN | Arduino D12
8/oranje (3) | Fire status | Direct | Arduino D13
9/zwart (4) | Laser control| ULN2001AN | Arduino A3
10/paars (4) | I<sup>2</sup>C SDL | Level converter | Arduino A4
11/groen (4) | I<sup>2</sup>C SDA | Level converter | Arduino A5
12/blauw (4) | Spare | - | Arduino A6

**4-channel Logic Level converter**
HV pin| HV | LV | LV pin
-- | -- | -- | -- |
-- | HV1 | LV1 | --
-- | HV2 | LV2 | --
UBEC +5V | HV | LV | pin #17 - DC power 3V3 
UBEC GND | GND (HV) | GND (LV) | pin #20 - Ground
SDA (A4) | HV3 | LV3 | pin #3 - SDA1, I<sup>2</sup>C
SDL (A5) | HV4 | LV4 | pin #5 - SCL1, I<sup>2</sup>C

**Level converter**
Input | ULN2001AN | ULN2001AN | Output
-- | -- | -- | -- |
IR ctrl (GPIO) - 2.2kΩ | Input Pin 1B | Output Pin 1C | LED(-) ~330Ω~
Turret led (GPIO) - 2.2kΩ  | Input Pin 2B | Output Pin 2C | LED(-) ~330Ω~
(spare) (GPIO) - 2.2kΩ | Input Pin 3B | Output Pin 3C | -
Fire ctrl(D12) - 800Ω | Input Pin 4B | Output Pin 4C | Motor(-) (White)
"| Input Pin 5B | Output Pin 5C | "
" | Input Pin 6B | Output Pin 6C | "
Laser ctrl (A3) - 2.2kΩ | Input Pin 7B | Output Pin 7C | LED(-) ~220Ω~
GND | E (Enable Pin) | COM (Common pin) | +5V (UBEC)

