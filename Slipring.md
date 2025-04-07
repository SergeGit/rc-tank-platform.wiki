# Introduction
The **Slip Ring** is installed in the hull at the base of the rotating ring of the turret. It interfaces directly with the stationary part of the hull and the rotary part allows for the 360 degrees rotation of the rotor.

# Functions
The slipring allows for uninterrupted rotation of the turret. The slipring provides power and control signals through the rotating frame of the tank platform. The slip ring is of type _12 wires, 22mm diameter, max 240V @ 2A_.

# Interface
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

# Circuit
![image](https://github.com/user-attachments/assets/d9671d0b-c105-417e-80e2-b65fb8783c2f)
    Components:
     slipring     SNM022A-12, 12 wire (2A) 