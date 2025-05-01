# RC Tank Hull Controller Documentation

## Overview

The RC Tank Hull Controller is an Arduino Nano-based system that acts as an I2C slave to a Raspberry Pi Turret Controller. The system provides comprehensive control over a model tank's movement, weapons systems, and lighting.

The controller architecture is modular, separating functionality into distinct systems:

- **BMS (Battery Management System)**: Monitors and controls battery voltage
- **Tracks**: Controls tank forward/backward movement and turning
- **Turret**: Controls turret rotation and elevation
- **Weapons**: Controls cannon, laser, and IR emitters
- **Lights**: Controls front and rear lighting systems
- **Motor Control**: Unified system for multiple motor types with speed ramping

## Hardware Requirements

- Arduino Nano microcontroller
- Motor drivers:
  - Cytron motor drivers for tracks
  - L293D motor drivers for turret controls
- Voltage divider for battery monitoring
- Relay for battery control (optional)
- LED lights for front/rear indicators
- Cannon, laser, and IR emitter components
- Appropriate wiring and power supply

## Pin Configuration

All pin assignments are centralized in `config.h` for easy modification. Key pin assignments include:

### Battery Management
- Battery Voltage: A0
- Battery Relay: A1

### Lights
- Front Lights: A2
- Rear Lights: A7

### Weapons
- Cannon: 13 (also built-in LED)
- Laser: A3
- IR Light: 6
- Cannon Fired Interrupt: 2

### Track Motors (Cytron)
- Left Track PWM1: 3
- Left Track PWM2: 9
- Right Track PWM1: 10
- Right Track PWM2: 11

### Turret Motors (L293D)
- Rotation Enable: 5
- Rotation Input 1: 8
- Rotation Input 2: 7
- Elevation Enable: 6
- Elevation Input 1: 4
- Elevation Input 2: 12

## I2C Communication Protocol

The controller operates as an I2C slave at address `0x08` (configurable in `config.h`). It responds to commands from the Raspberry Pi master.

### Command Format
Commands typically consist of two bytes:
1. Command byte (identifies the action)
2. Data byte (parameter for the action)

### Command Codes

| Command | Hex Code | Description | Data Range |
|---------|----------|-------------|------------|
| Turret Rotate | 0x10 | Controls turret rotation | 0-200 (maps to -100 to +100) |
| Turret Elevate | 0x11 | Controls turret elevation | 0-200 (maps to -100 to +100) |
| Tracks Move | 0x20 | Controls forward/backward movement | 0-200 (maps to -100 to +100) |
| Tracks Turn | 0x21 | Controls left/right turning | 0-200 (maps to -100 to +100) |
| Laser Toggle | 0x30 | Toggles laser on/off | 0 (off) or 1 (on) |
| IR Toggle | 0x31 | Toggles IR emitter on/off | 0 (off) or 1 (on) |
| Cannon Fire | 0x32 | Fires cannon | Duration (see config) |
| Front Lights | 0x40 | Controls front lights | 0 (off), 1 (on), 2 (blinking) |
| Rear Lights | 0x41 | Controls rear lights | 0 (off), 1 (on), 2 (blinking) |
| Get Battery | 0xE0 | Request battery info | N/A |
| Get Position | 0xE1 | Request position data | N/A |
| Get Cannon Status | 0xE2 | Request cannon ready state | N/A |
| Get GPS | 0xE3 | Request GPS data | N/A |
| Get All Sensors | 0xEF | Request all sensor data | N/A |
| Get Status | 0xF0 | Request system status | N/A |
| Emergency Stop | 0xFF | Emergency stop all systems | 0 (stop), 1 (resume) |

### Response Format

The controller responds with varying amounts of data depending on the command:

| Command | Response Size | Response Format |
|---------|---------------|----------------|
| Get Battery | 5 bytes | Battery data (voltage, type, relay state) |
| Get Position | 4 bytes | Position data (x, y coordinates as uint16) |
| Get Cannon Status | 1 byte | Cannon ready state (0 or 1) |
| Get GPS | 8 bytes | GPS coordinates (latitude, longitude as uint16) |
| Get All Sensors | 16 bytes | Combined sensor data |
| Get Status | 1 byte | Status flags (see below) |

#### Status Byte Flags
- Bit 0: Cannon ready state
- Bit 1: Laser on
- Bit 2: IR emitter on
- Bit 3: Front lights on/blinking
- Bit 4: Rear lights on/blinking
- Bit 5: Battery relay enabled
- Bit 6: Error state
- Bit 7: Emergency stop active

## Subsystem Details

### Battery Management System (BMS)

The BMS monitors battery voltage through a voltage divider connected to analog pin A0. It can:
- Detect battery type
- Enable/disable a battery relay
- Provide battery status information
- Implement voltage compensation for motors

Key functions:
- `setupBatteryManagement()`: Initialize the BMS
- `updateBatteryManagement()`: Regularly update battery readings
- `updateBatteryVoltage()`: Get current battery voltage
- `detectBatteryType()`: Auto-detect the battery type
- `enableRelay()`: Control the battery relay

### Motor Control System

The unified motor control system handles both track and turret motors. It features:
- Support for multiple motor types (L293D, Cytron)
- Smooth speed ramping
- Voltage compensation based on battery level
- Minimum speed thresholds to overcome inertia

Key functions:
- `registerL293DMotor()`: Add an L293D motor to the control system
- `registerCytronMotor()`: Add a Cytron motor to the control system  
- `setMotorSpeed()`: Set target speed (-100 to 100)
- `stopMotor()`: Immediately stop a specific motor
- `stopAllMotors()`: Emergency stop all motors
- `updateMotors()`: Update motor speeds (call in main loop)

### Tracks Control

Controls the tank's movement using two track motors in a differential drive configuration.

Key functions:
- `handleTracksMove()`: Process forward/backward movement commands
- `handleTracksTurn()`: Process turning commands
- `setArcadeDriveInput()`: Direct joystick-style control
- `trackdrive()`: Set left and right track speeds directly
- `emergencyStopTracks()`: Immediately stop both tracks

### Turret Control

Controls the turret's rotation and elevation motors.

Key functions:
- `handleTurretRotate()`: Process turret rotation commands  
- `handleTurretElevate()`: Process turret elevation commands
- `stopTurret()`: Stop all turret motors

### Weapons System

Controls the tank's weapons systems including cannon, laser, and IR emitter.

Key functions:
- `handleCannonFire()`: Fire the cannon for a specified duration
- `handleLaserToggle()`: Toggle the laser on/off
- `handleIrToggle()`: Toggle the IR emitter on/off
- `getIsCannonReady()`: Check if cannon is ready to fire

### Light Control

Controls the tank's front and rear lights with support for blinking.

Key functions:
- `handleFrontLights()`: Control front lights
- `handleRearLights()`: Control rear lights
- `getFrontLightState()`: Get current front light state
- `getRearLightState()`: Get current rear light state

## System States

The controller can be in one of three states:
1. **STATE_NORMAL**: Normal operation
2. **STATE_ERROR**: Error detected
3. **STATE_EMERGENCY_STOP**: Emergency stop activated

## Error Handling and Safety Features

The system includes several safety features:
- Watchdog timer (1-second timeout)
- Emergency stop command
- Input validation for all commands
- Battery voltage monitoring
- LED indicators for system state

## Configuration Parameters

All configurable parameters are centralized in `config.h`:

### Timing Configuration
- Battery check interval: 2000ms
- Light blink interval: 500ms
- Motor update interval: 20ms
- Cannon cooldown period: 2000ms

### Motor Control Parameters
- Default ramp step: 5 PWM units per update
- Track motor minimum threshold: 20 PWM units
- Turret motor minimum threshold: 25 PWM units

### Battery Monitoring
- Voltage divider values: R1=100kΩ, R2=22kΩ
- Reference voltage: 5.0V
- Readings for moving average: 10

## Usage Examples

### Initializing the System
```cpp
#include "main.h"

void setup() {
  // All subsystems are initialized in main.cpp's setup()
  // No additional setup required
}

void loop() {
  // All subsystem updates are handled in main.cpp's loop()
  // No additional loop code required
}
```

### Sending Commands from Raspberry Pi
```python
import smbus
import time

# Create I2C bus
bus = smbus.SMBus(1)  # Use 0 for older Raspberry Pi models

# I2C address of the Arduino
ARDUINO_ADDRESS = 0x08

# Command codes
CMD_TRACKS_MOVE = 0x20
CMD_CANNON_FIRE = 0x32
CMD_FRONT_LIGHTS = 0x40

# Move forward at half speed
bus.write_byte_data(ARDUINO_ADDRESS, CMD_TRACKS_MOVE, 150)  # 150 maps to +50 speed

# Fire cannon with medium duration
bus.write_byte_data(ARDUINO_ADDRESS, CMD_CANNON_FIRE, 128)  # ~half max duration

# Turn on front lights
bus.write_byte_data(ARDUINO_ADDRESS, CMD_FRONT_LIGHTS, 1)  # 1 = on

# Request battery data
bus.write_byte(ARDUINO_ADDRESS, 0xE0)
battery_data = bus.read_i2c_block_data(ARDUINO_ADDRESS, 0, 5)
voltage = (battery_data[0] | (battery_data[1] << 8)) / 100.0  # Convert to voltage
print(f"Battery: {voltage}V")
```

## Troubleshooting

### Common Issues

1. **Motors not responding:**
   - Check motor driver connections
   - Verify battery voltage is sufficient
   - Ensure motor speed exceeds minimum threshold

2. **I2C communication errors:**
   - Verify I2C address matches in both devices
   - Check SDA/SCL connections
   - Reduce I2C speed if experiencing issues
   - Use pull-up resistors on SDA/SCL lines

3. **Erratic behavior:**
   - Check for adequate power supply
   - Verify no pin conflicts exist
   - Check for proper grounding
   - Isolate motor power from logic power if possible

4. **System repeatedly resets:**
   - Watchdog timer may be triggering
   - Ensure loop() executes quickly enough
   - Add wdt_reset() calls if needed in long operations

## Extending the System

### Adding New Motors

```cpp
// In your setup function:
byte newMotorIndex = registerL293DMotor(
  9,    // Enable pin (PWM)
  10,   // Input 1 pin
  11,   // Input 2 pin
  "New Motor",  // Name for diagnostics
  25    // Minimum threshold
);

// In your command handler:
void handleNewMotorCommand(byte data) {
  // Convert data (0-200) to speed (-100 to 100)
  int speed = data - 100;
  setMotorSpeed(newMotorIndex, speed);
}
```

### Adding New Commands

1. Add new command code in main.h:
```cpp
#define CMD_NEW_FEATURE 0x50
```

2. Add command handler in processCommand() in main.cpp:
```cpp
case CMD_NEW_FEATURE:
  handleNewFeature(data);
  break;
```

3. Create the handler function:
```cpp
void handleNewFeature(byte data) {
  // Your implementation here
}
```

## License and Credits

This controller software was designed for Arduino Nano to control an RC tank.

---

**Note:** This documentation covers the functionality shown in the provided code files. Additional functionality may require updates to this documentation.
