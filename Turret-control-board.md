
**4-channel Logic Level converter**
HV pin| HV | LV | LV pin
-- | -- | -- | -- |
-- | HV1 | LV1 | --
-- | HV2 | LV2 | --
UBEC +5V | HV | LV | pin #17 - DC power 3V3 
UBEC GND | GND (HV) | GND (LV) | pin #20 - Ground
SDA (A4) | HV3 | LV3 | pin #3 - SDA1, I<sup>2</sup>C
SDL (A5) | HV4 | LV4 | pin #5 - SCL1, I<sup>2</sup>C

**Level converter**
Input | ULN2001AN | ULN2001AN | Output
-- | -- | -- | -- |
IR ctrl (GPIO) - 2.2kΩ | Input Pin 1B | Output Pin 1C | LED(-) 330Ω
Turret led (GPIO) - 2.2kΩ  | Input Pin 2B | Output Pin 2C | LED(-) 330Ω
(spare) (GPIO) - 2.2kΩ | Input Pin 3B | Output Pin 3C | -
Fire ctrl(D12) - 800Ω | Input Pin 4B | Output Pin 4C | Motor(-) (White)
"| Input Pin 5B | Output Pin 5C | "
" | Input Pin 6B | Output Pin 6C | "
Laser ctrl (A3) - 2.2kΩ | Input Pin 7B | Output Pin 7C | LED(-) 100Ω
GND | E (Enable Pin) | COM (Common pin) | +5V (UBEC)
