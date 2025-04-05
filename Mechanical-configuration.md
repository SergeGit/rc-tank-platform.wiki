# TODO
Add pictures and schematic overview of Electrical configuration

power consumption: https://www.pidramble.com/wiki/benchmarks/power-consumption

* Add block diagram for power & control. 
* Batteries connect to `Battery control board`. 
* Battery voltage to `Hull control board` and `Track controller` 
* Control voltage to `Hull control board`
* Slipring in between
* Control voltage to `Level controller` and `Turret controller`


![image](https://github.com/user-attachments/assets/927574e2-30d0-468e-a294-29c8944bec1f)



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
* Tank lights (Front lights, rear lights)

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
5/l_blauw (3) | Spare | - | 
6/grijs (3) | Spare | - | 
7/l_bruin (3) | Fire ctrl | ULN2001AN | Arduino D12
8/oranje (4) | Fire status | Direct | Arduino D13
9/zwart (3) | Laser control| ULN2001AN | Arduino A3
10/paars (4) | I<sup>2</sup>C SDA | Level converter | Arduino A4
11/groen (4) | I<sup>2</sup>C SDL | Level converter | Arduino A5
12/blauw (4) | Spare | - | Arduino A6
