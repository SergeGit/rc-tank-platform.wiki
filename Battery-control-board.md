# Introduction
The battery control board powers the electronics of the tank platform and supports a wide input voltage range from **7V to 40V**. It not only monitors the battery voltage but also controls the connection and disconnection of the main battery. Additionally, a backup battery can be installed to ensure automatic switchover in the event of a main battery failure.


## TODO
The following is still open for the Battery control circuit:
- [ ] Install `S1`and control with `A0`
- [ ] Interface connector diagram
- [ ] Make picture and mark the connection points x1, x2 etc


`S1` is not yet installed and should be selected to be small enough not to be caught by rotating turret.

# Functions
The circuit provides the following key functionalities:
## Main Battery Connection

- **Voltage monitoring** via a voltage divider  
- **Mechanical ON/OFF switch** for manual control of the main battery

## Backup Battery Connection

- **Automatic switchover** to the backup battery in case the main battery fails

## External Control and Monitoring

The supply circuit is monitored and controlled by an **Arduino** on the `Hull control board`, providing the following functions:

1. **Battery Voltage Measurement**
   - Identify the connected battery from a predefined list  
   - Assess the battery’s state of charge (SoC)  
   - Calculate the appropriate PWM output voltage

2. **Battery Connection Control**
   - Automatically connect or disconnect the battery based on its SoC  
   - Enable or disable power-saving mode as needed

# Circuit
![Power Supply Circuit](https://user-images.githubusercontent.com/22202747/229794223-c2010877-ad36-4d6c-b173-5b1734857ddf.png)

    Components:
     resistor   R1 = 100 kΩ
     resistor   R2 = 22 kΩ
     resistor   R3 = 720 Ω
     resistor   R4 = 22 kΩ
     diode      D1 = 1N4004 (400V, 1A)
     LED        D2 = Green
     transistor M1 = IRF3530 p-channel MOSFET
     relay      S1 = Relay
     switch     S2 = Mechanical switch



