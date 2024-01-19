# TODO
Add pictures and schematic overview of Electrical configuration

# Introduction 
The RC tank can be separated into two main spaces. These are the:
* Hull
* Turret

The hull is the main body of the tank in which the most space is available for placement of the electronics. The Turret sits on top of the hull connected via a turret ring. The turret houses the main gun and as a result has limited space available inside. 

The turret can rotate independently from the Hull. The wiring of the control and power signals are routed via a slip ring to allow 360 degrees of rotation.

# Hull
The tank components in the hull of the tank are:
* Tank track motors (2x DC motor)
* Turret rotation motor
* Tank lights (Front lights, back lights)

The added electronics are: 
* Main battery / backup battery
* Battery control board
* Battery elimination circuit (UBEC)
* [[Power control board | Power controller]]
* Tank track 2-channel motor driver
* Slip ring 

The control supply circuitry generates a stable control supply voltage of +5V from the batteries for the different controllers and the LV components.
The battery supply can be either from the main battery or the backup battery as long as the battery voltage is > 6V.  

# Turret
The turret has the following tank components:
* Gun elevation motor
* Fire control motor
* Fire feedback sensor
* Turret IR LED
* Turret IR sensor
* Gun light (Red LED)

The added electronics to the turret are: 
* Turret circuit board
* Raspberry pi (zero W/ 3B+)
* Camera 
* Laser indicator (Laser LED)

# Slip ring
The slip ring is of type _12 wires, 22mm diameter, max 240V @ 2A_.
The following connections are foreseen:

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
IR ctrl (GPIO) - 2.2kΩ | Input Pin 1B | Output Pin 1C | LED(-) 330Ω
Turret led (GPIO) - 2.2kΩ  | Input Pin 2B | Output Pin 2C | LED(-) 330Ω
(spare) (GPIO) - 2.2kΩ | Input Pin 3B | Output Pin 3C | -
Fire ctrl(D12) - 800Ω | Input Pin 4B | Output Pin 4C | Motor(-) (White)
"| Input Pin 5B | Output Pin 5C | "
" | Input Pin 6B | Output Pin 6C | "
Laser ctrl (A3) - 2.2kΩ | Input Pin 7B | Output Pin 7C | LED(-) 100Ω
GND | E (Enable Pin) | COM (Common pin) | +5V (UBEC)

