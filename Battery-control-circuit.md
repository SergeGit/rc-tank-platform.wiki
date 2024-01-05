# Introduction
The power supply for the electronics consists of a range of batteries that can be connected (voltage range 7V - 40V). 
The following functionality is realized with the circuit:
* Main battery connection, with the following functions
  * Voltage divider measurement on main battery
  * Mechanical switch ON/OFF of main battery
* Backup battery connection
  * Automatic switchover on main battery loss

The supply circuit is measured and controlled by the Arduino and has the following functions:
1. Measure the battery voltage
   1. To determine which battery is connected from list of batteries 
   2. Determine the state of charge
   3. Calculate voltage output for PWM voltage output
2. Connect/ disconnect the battery
   1. Close/open battery circuit connection based on state of charge
   2. Enable / disable power saving mode tank

# Circuit
![image](https://user-images.githubusercontent.com/22202747/229794223-c2010877-ad36-4d6c-b173-5b1734857ddf.png)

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
