# Hull
The hull of the tank houses the:

## Main supply circuit
The main supply circuitry consists of:
  * Main battery (11.1V LiPo)
  * Backup battery (7.2V NiMh)
  * Battery voltage measurement  
  * Battery protection circuit
  * Backup selector circuit

These are all connected on a main supply board. 

## Control supply circuit
The control supply circuit consists of:
  * Battery Elimination circuit (UBEC)

The control supply circuitry generates a stable control supply voltage of +5V from the batteries for the different controllers and the LV components.
The battery supply can be either from the main battery or the backup battery as long as the battery voltage is > 6V.  


## Power control circuitry
 * Arduino Nano (hardware controller)
 * L293D motor drivers (Turret rotation and elevation)
 * Motor Fire control

## Tank track setup
  * Track motors (2x DC motors)
  * 2-channel motor driver Cytron MDD3A

## Turret rotation setup
  * L293D motor controller
  * 2-channel motor driver Cytron MDD3A

## Slip ring

* DC motor drive
* Tank tracks (DC motors)
* Slip ring
* Turret rotation motor (?)

# Turret
The turret can rotate independently from the Hull. The wiring of the control an power signals are routed via a slip ring to allow 360 degrees of rotation.
The turret has the following components:
* Raspberry pi 3
* Camera + mount
* Laser indicator
* Control circuit extension board
* Turret elevation motor 
* Fire control motor
* (Standby battery)

# Slip ring
The slip ring is of type _Sleepring met flens - 22mm diameter, 12 draden, max 240V @ 2A_.
The following connections are foreseen:

Wire no. | Function
-- | --
1 | +5V
2 | GND
3 | Turret elevation +
4 | Turret elevation -
5 | Fire Ctrl +
6 | Fire Ctrl -
7 | Fire status (- GND)
8 | External connection +
9 | External connection -
10 | IR led (- GND)
11 | Raspi-Arduino link +
12 | Raspi-Arduino link -

