# Supply

## Battery supply
|LiPo Battery Specifications:||
|--|--|
Configuration | 2S1P
Nominal Voltage | 7.4V
Usable Voltage Range | 6.0 – 8.4V
Capacity | 500mAh
Max Discharge | 15C (7.5A)
Internal Resistance | 0.14Ω

A second battery will be connected in parallel seperated by batteries. The main battery can be switched off in low power mode.

## Control supply (+5V)
A regulated +5V supply from the battery shall serve for the control circuits and the smaller DC motors.
A battery elimination circuit (switching BEC or UBEC) will provide the necessary power to the control circuits.

|UBEC specification||
|--|--|
|Input range range| ...V|
|Regulated / switching ||
|Output | +5V|
|Current||

|Control users | Current |
|--| --|
|Arduino Nano | 19 mA (no pins)|
|Raspberri Pi 3 | 2.5 A (recommended) |
|Raspberry Pi pico | 1.3 mA (sleep), 93 mA (full load) |
|DC motor 1 | |
|DC motor 2 | |
 
[Link - Power consumption benchmarks](https://www.pidramble.com/wiki/benchmarks/power-consumption)
[Link - How to power Raspberry](https://robocraze.com/blogs/post/how-do-i-power-my-raspberry-pi)

## Track motor supply