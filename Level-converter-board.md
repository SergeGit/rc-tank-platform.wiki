# Introduction
The battery control board powers the electronics of the tank platform and supports a wide input voltage range from **7V to 40V**. It not only monitors the battery voltage but also controls the connection and disconnection of the main battery. Additionally, a backup battery can be installed to ensure automatic switchover in the event of a main battery failure.


## TODO


# Functions
The circuit provides the following key functionalities:
## Level conversion

- **Voltage monitoring** via a voltage divider  
- **Mechanical ON/OFF switch** for manual control of the main battery

## Darlington array

- **Automatic switchover** to the backup battery in case the main battery fails

## Fixed connection point


# Circuit

![image](https://github.com/user-attachments/assets/5fcf2d75-f088-4db4-81b8-1b913c2fa46c)

    Components:
     resistor     R1 = 2.2 kΩ
     resistor     R2 = 2.2 kΩ
     resistor     R3 = 2.2 kΩ
     resistor     R4 = 2.2 kΩ
     resistor     R5 = 2.2 kΩ
     resistor     R6 = 330 Ω
     resistor     R7 = 330 Ω
     resistor     R8 = 100 Ω
     transistor   U1 = ULN2001A
     array
     Logic Level  B1 = I2C Logic Level Converter Bi-Directional
     converter




