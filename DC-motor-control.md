All the motors on the tank are DC motors. 
The tracks are driven by two DC motors and are connected through an gearbox such that the upper DC motor (M1) connects to the left track. The lower motor (M2) connects to the right track. 

The motors have a brown and a white wire and the brown wire is facing forward in the connection for both. Up to the speed controller, the DC motors are connecten inThe speed controller will jafe
connecting them CW and CCW to one another.

# Track motor control
The information from the track motors as measured from the Heng Long speed controller saw the motors being loaded as in the table below.
It is expected that the motor nominal voltage have a normal operating voltage of 5V. The battery voltage is 7,2V or 11V.

  | Motor R   (Track R) |   | Motor L   (Track L) |  
-- | -- | -- | -- | --
Full Forward | 4,01 V | FWD | -3,95 V | FWD
Full Backward | -4,01 V | REV | 3,60 V | REV
Full Right | -3,48 V | REV | -3,65 V | FWD
Full Left | 3,52 V | FWD | 3,62 V | REV
Full FWD + R | 0,39 V | FWD | -3,95 V | FWD
Full FWD + L | 3,45 V | FWD | -0,54 V | FWD
Full REV + R | -0,45 V | REV | 4,18 V | REV
Full Rev + L | -4,01 V | REV | 0,49 V | REV

## PWM speed control 
### L298N Dual H-Bridge Motor Driver
Specification:
* Driver: L298N Dual H Bridge DC Motor Driver
* Power Supply: DC 5 V - 35 V
* Peak current: 2 Amp
* Operating current range: 0 ~ 36mA
* Control signal input voltage range :
* Low: -0.3V ≤ Vin ≤ 1.5V.
* High: 2.3V ≤ Vin ≤ Vss.
* Enable signal input voltage range :
* Low: -0.3 ≤ Vin ≤ 1.5V (control signal is invalid).
* High: 2.3V ≤ Vin ≤ Vss (control signal active).
* Maximum power consumption: 20W (when the temperature T = 75 ℃).
* Storage temperature: -25 ℃ ~ +130 ℃.
* On-board +5V regulated Output supply (supply to controller board i.e. Arduino).
* Size: 3.4cm x 4.3cm x 2.7cm 

### MDD3A Cytron 3Amp 4-16 V DC Motor Driver (2 Channels)
Specification:

![MDD3](https://user-images.githubusercontent.com/22202747/211113358-86738d5a-50f2-47d3-9f8e-69dead46222b.png)


No | Parameters | Min | Max | Unit
-- | -- | -- | -- | --
1 | Power Input Voltage (Vin) | 4 | 16 | VDC
2 | Maximum Motor Current | - | 3 | A continuous
 | | | - | 5 | A Peak (< 5 seconds)
3 | Logic Input Voltage (M1A, M1B, M2A, M2B) | 0 | 0.5 | V (Low level)
 | | | 1.7 | 12 | V (High level)
4 | PWM Frequency (output frequency = input frequency) | DC | 20 | KHz
5 | DC +5V Output Maximum Current | - | 200 | mA


[Link - Cytron website specs](https://www.cytron.io/p-3amp-4v-16v-dc-motor-driver-2-channels)



