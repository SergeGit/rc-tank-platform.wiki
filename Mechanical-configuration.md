# Hull
The hull of the tank houses the:
* Main battery supply (LiPo)
* Battery Elimination circuit (UBEC) - 
* +5V control circuitry board 
* Hardware controller (Arduino Nano)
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

