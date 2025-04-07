# Introduction
The **Slip Ring** is mounted at the base of the turret, within the hull. It connects the stationary part of the hull to the rotating turret ring, enabling continuous 360-degree rotation while maintaining electrical connections between the two sections.

# Functions
The slip ring ensures uninterrupted power and signal transmission to the rotating turret. It carries both power and control lines across the rotating frame of the tank platform.

The model used is a **12-wire, 22mm diameter slip ring**, rated for **up to 240V at 2A** per channel.

# Interface

| Wire No. / Color     | Function           | Note             | Connection Point               |
|----------------------|--------------------|------------------|--------------------------------|
| 1 / Red (1)          | Supply             | –                | +5V from Distribution Board    |
| 2 / White (1)        | Ground             | –                | GND from Distribution Board    |
| 3 / Brown (2)        | Turret Elevation   | Direct           | Out1 – Turret Motor (Red)      |
| 4 / Yellow (2)       | Turret Elevation   | Direct           | Out2 – Turret Motor (Blue)     |
| 5 / Light Blue (3)   | Spare              | –                | –                              |
| 6 / Grey (3)         | Spare              | –                | –                              |
| 7 / Light Brown (3)  | Fire Control       | Via ULN2001A     | Arduino D12                    |
| 8 / Orange (4)       | Fire Status        | Direct           | Arduino D13                    |
| 9 / Black (3)        | Laser Control      | Via ULN2001A     | Arduino A3                     |
| 10 / Purple (4)      | I²C SDA            | Level Converter  | Arduino A4                     |
| 11 / Green (4)       | I²C SCL            | Level Converter  | Arduino A5                     |
| 12 / Blue (4)        | Spare              | –                | Arduino A6                     |

# Circuit
![slip ring circuit](https://github.com/user-attachments/assets/d9671d0b-c105-417e-80e2-b65fb8783c2f)

    Components:
     slipring     SNM022A-12, 12 wire (2A) 