# Introduction
The **Level Converter Board** is installed within the turret of the tank. It interfaces directly with the secondary side of the slip ring and serves as a key component in the communication and control system between the turret and the hull.

This board performs several critical functions, including acting as the main interface for the slip ring, handling I²C logic level conversion, and controlling various outputs via a transistor (Darlington) array

# Functions
The board provides the following key functionalities:

## Logic Level Conversion
The turret controller (Raspberry Pi) and the hull controller (Arduino) communicate via the I²C protocol. However, the 5V logic level of the Arduino is incompatible with the 3.3V logic level of the Raspberry Pi. A bi-directional 4-channel logic level converter on the board bridges this gap, enabling safe and reliable communication between the two devices.  

## Darlington Transistor Array
To minimize the number of signal lines passing through the slip ring, the board includes a ULN2001A Darlington transistor array. This array controls high-voltage outputs, including the firing motor and the laser LED, based on control signals from the hull controller. Meanwhile, the turret controller manages the IR LED and the turret status LED.

# Interface


# Circuit

![image](https://github.com/user-attachments/assets/5e9baf99-9ee4-4381-b7b0-3c0c1d7e6784)

    Components:
     resistor     R1-R5 = 2.2 kΩ
     resistor     R6-R7 = 330 Ω
     resistor     R8 = 100 Ω
     transistor   U1 = ULN2001A
     array
     Logic Level  B1 = Bi-directional I²C Logic Level Converter (5V ↔ 3.3V)
     converter




