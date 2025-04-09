# Remote Control Tank Documentation

## 4. Operating Modes - Detailed Diagrams

### 4.1 Local Control Mode

```mermaid
flowchart TD
    subgraph "User Input"
        PS3[PS3 Controller]
    end
    
    subgraph "Turret Controller (Raspberry Pi)"
        BT[Bluetooth Receiver]
        UIP[User Input Processing]
        CMD[Command Generator]
        I2CM[I2C Master Interface]
    end
    
    subgraph "Hull Controller (Arduino)"
        I2CS[I2C Slave Interface]
        MOTOR[Track Control]
        LIGHTS[Lights Control]
        TURRET[Turret Control]
        WEAPON[Weapon Systems]
    end
    
    subgraph "Physical Systems"
        TRACKS[Track Motors]
        TROT[Turret Rotation Motor]
        TELEV[Turret Elevation Motor]
        FRONTL[Front Lights]
        BACKL[Back Lights]
        TURTL[Turret Light]
        LASER[Laser Sight]
        IR[IR Light]
        CANNON[Cannon]
    end
    
    PS3 -->|Bluetooth Commands| BT
    BT --> |Mapping| UIP
    UIP -->|Processed Commands| CMD
    CMD -->|Command Packets| I2CM
    I2CM <-->|I2C Bus| I2CS
    I2CS --> MOTOR
    I2CS --> LIGHTS
    I2CS --> TURRET
    I2CS <--> WEAPON
    
    MOTOR -->|PWM | TRACKS
    TURRET -->|PWM | TROT
    TURRET -->|PWM | TELEV
    LIGHTS -->|ON/OFF | FRONTL
    LIGHTS -->|ON/OFF | BACKL
    LIGHTS -->|ON/OFF | TURTL
    WEAPON -->|ON/OFF | LASER
    WEAPON -->|ON/OFF | IR
    WEAPON -->|Pulse| CANNON
    CANNON -->|Status| WEAPON
```
```mermaid
---
config:
      theme: redux
---
flowchart TD
    subgraph "User Interface"
        UI[User Interface]
    end
  
    subgraph "Turret Controller (Raspberry Pi)"
        FBPROC[Feedback Processing]        
        I2CM[I2C Master Interface]
    end
    
    subgraph "Hull Controller (Arduino)"
        I2CS[I2C Slave Interface]
        SENSORS[Sensors & Measurements]
    end
    

    SENSORS -->|Measurements| I2CS
    I2CS -->|I2C Bus| I2CM
    I2CM -->|Processed Data| FBPROC
    FBPROC --> |Visualisation| UI
```


**Local Control Mode Key Features:**
- Direct 1:1 mapping between PS3 controller inputs and tank actions
- Low latency response for precise control
- All systems manually operated by the user
- Real-time feedback through controller and visual observation

### 4.2 Remote Control Mode

```mermaid
flowchart TD
    subgraph "User Input"
        KB[Keyboard/Web Interface]
    end
    
    subgraph "Network"
        WIFI[WiFi/Network]
    end
    
    subgraph "Turret Controller (Raspberry Pi)"
        WS[Web Server]
        CMD[Command Generator]
        I2CM[I2C Master Interface]
        CAM[Camera Feed]
        STREAM[Video Streaming]
    end
    
    subgraph "Hull Controller (Arduino)"
        I2CS[I2C Slave Interface]
        MOTOR[Motor Control]
        LIGHTS[Lights Control]
        TURRET[Turret Control]
        WEAPON[Weapon Systems]
    end
    
    subgraph "Physical Systems"
        TRACKS[Track Motors]
        TROT[Turret Rotation Motor]
        TELEV[Turret Elevation Motor]
        FRONTL[Front Lights]
        BACKL[Back Lights]
        TURTL[Turret Light]
        LASER[Laser Sight]
        IR[IR Light]
        CANNON[Cannon]
        CAMERA[Camera]
    end
    
    KB -->|Web Commands| WIFI
    WIFI --> WS
    WS -->|Processed Commands| CMD
    CMD -->|Command Packets| I2CM
    I2CM -->|I2C Bus| I2CS
    I2CS --> MOTOR
    I2CS --> LIGHTS
    I2CS --> TURRET
    I2CS --> WEAPON
    
    MOTOR -->|PWM Signals| TRACKS
    TURRET -->|PWM Signals| TROT
    TURRET -->|PWM Signals| TELEV
    LIGHTS -->|ON/OFF Signals| FRONTL
    LIGHTS -->|ON/OFF Signals| BACKL
    LIGHTS -->|ON/OFF Signals| TURTL
    WEAPON -->|ON/OFF Signal| LASER
    WEAPON -->|ON/OFF Signal| IR
    WEAPON -->|Fire Pulse| CANNON
    
    CAMERA --> CAM
    CAM --> STREAM
    STREAM -->|Video Feed| WIFI
    WIFI -->|Video Display| KB
    
    %% Feedback Path
    subgraph "Feedback"
        SENSORS[Sensors & Measurements]
        FBPROC[Feedback Processing]
        TELEMETRY[Telemetry Display]
    end
    
    SENSORS -->|Measurements| I2CS
    I2CS -->|Feedback Data| I2CM
    I2CM -->|Processed Data| FBPROC
    FBPROC --> TELEMETRY
    TELEMETRY -->|Status Display| WIFI
    WIFI -->|Status Updates| KB
```

**Remote Control Mode Key Features:**
- Control via web interface from any networked device
- Video feed provides visual feedback
- Telemetry data displayed on web interface
- Potentially higher latency than local control
- Same manual control capabilities as Local Mode, different interface

### 4.3 Semi-Automatic Mode

#### 4.3.1 Auto-Aim Submode

```mermaid
flowchart TD
    subgraph "User Input"
        CTRL[PS3 Controller/Web Interface]
    end
    
    subgraph "Turret Controller (Raspberry Pi)"
        INPUT[Input Receiver]
        CMD[Manual Movement Commands]
        VISION[Computer Vision]
        TARGET[Target Tracking]
        TAIM[Turret Aiming Algorithm]
        TCMD[Turret Command Generator]
        I2CM[I2C Master Interface]
    end
    
    subgraph "Hull Controller (Arduino)"
        I2CS[I2C Slave Interface]
        MOTOR[Motor Control]
        TURRET[Turret Control]
        WEAPON[Weapon Systems]
    end
    
    subgraph "Physical Systems"
        TRACKS[Track Motors]
        TROT[Turret Rotation Motor]
        TELEV[Turret Elevation Motor]
        CAMERA[Camera]
        LASER[Laser Sight]
        CANNON[Cannon]
    end
    
    CTRL -->|Movement Commands| INPUT
    INPUT --> CMD
    CMD -->|Track Commands| I2CM
    
    CAMERA -->|Video Feed| VISION
    VISION -->|Object Detection| TARGET
    TARGET -->|Target Coordinates| TAIM
    TAIM -->|Turret Positioning| TCMD
    TCMD -->|Automatic Aim Commands| I2CM
    
    I2CM -->|I2C Bus| I2CS
    I2CS --> MOTOR
    I2CS --> TURRET
    I2CS --> WEAPON
    
    MOTOR -->|PWM Signals| TRACKS
    TURRET -->|Auto-Adjusted PWM| TROT
    TURRET -->|Auto-Adjusted PWM| TELEV
    
    CTRL -->|Manual Fire Control| INPUT
    INPUT -->|Fire Command| I2CM
    I2CM -->|Fire Signal| I2CS
    WEAPON -->|Fire Pulse| CANNON
    WEAPON -->|ON/OFF Signal| LASER
```

**Auto-Aim Submode Key Features:**
- Tank movement under manual control
- Computer vision system automatically tracks detected targets
- Turret automatically aims at tracked target
- Firing remains under manual control for safety
- Combines human decision-making with automated precision

#### 4.3.2 Auto-Firing Submode

```mermaid
flowchart TD
    subgraph "User Input"
        CTRL[PS3 Controller/Web Interface]
    end
    
    subgraph "Turret Controller (Raspberry Pi)"
        INPUT[Input Receiver]
        CMD[Manual Movement Commands]
        VISION[Computer Vision]
        TARGET[Target Identification]
        TAIM[Turret Aiming Algorithm]
        FIRE[Fire Decision Logic]
        TCMD[Turret & Weapon Command Generator]
        I2CM[I2C Master Interface]
    end
    
    subgraph "Hull Controller (Arduino)"
        I2CS[I2C Slave Interface]
        MOTOR[Motor Control]
        TURRET[Turret Control]
        WEAPON[Weapon Systems]
    end
    
    subgraph "Physical Systems"
        TRACKS[Track Motors]
        TROT[Turret Rotation Motor]
        TELEV[Turret Elevation Motor]
        CAMERA[Camera]
        LASER[Laser Sight]
        CANNON[Cannon]
    end
    
    CTRL -->|Movement Commands| INPUT
    INPUT --> CMD
    CMD -->|Track Commands| I2CM
    
    CAMERA -->|Video Feed| VISION
    VISION -->|Object Classification| TARGET
    TARGET -->|Target Coordinates & Type| TAIM
    TAIM -->|Turret Positioning| TCMD
    
    TARGET -->|Target Confirmed| FIRE
    FIRE -->|Fire Decision| TCMD
    TCMD -->|Auto Aim & Fire Commands| I2CM
    
    I2CM -->|I2C Bus| I2CS
    I2CS --> MOTOR
    I2CS --> TURRET
    I2CS --> WEAPON
    
    MOTOR -->|PWM Signals| TRACKS
    TURRET -->|Auto-Adjusted PWM| TROT
    TURRET -->|Auto-Adjusted PWM| TELEV
    WEAPON -->|Auto Fire Pulse| CANNON
    WEAPON -->|ON/OFF Signal| LASER
    
    CTRL -->|Fire Override/Safety| INPUT
    INPUT -->|Safety Controls| I2CM
```

**Auto-Firing Submode Key Features:**
- Tank movement under manual control
- Computer vision identifies and classifies potential targets
- System automatically aims and fires at confirmed targets
- Human operator maintains override/safety control
- Fire decision logic includes confirmation and safety checks

### 4.4 Automatic Mode

```mermaid
flowchart TD
    subgraph "User Setup"
        SETUP[Initial Parameters & GPS Coordinates]
    end
    
    subgraph "Turret Controller (Raspberry Pi)"
        PARAMS[Mission Parameters]
        NAV[Navigation System]
        PATH[Path Planning]
        VISION[Computer Vision]
        OBSTACLE[Obstacle Detection]
        TARGET[Target Identification]
        DECISION[Decision Making Logic]
        CMD[Command Generator]
        I2CM[I2C Master Interface]
    end
    
    subgraph "Hull Controller (Arduino)"
        I2CS[I2C Slave Interface]
        MOTOR[Motor Control]
        TURRET[Turret Control]
        WEAPON[Weapon Systems]
        SENSORS[Sensor Reading]
    end
    
    subgraph "Physical Systems"
        TRACKS[Track Motors]
        TROT[Turret Rotation Motor]
        TELEV[Turret Elevation Motor]
        FRONTL[Front Lights]
        BACKL[Back Lights]
        TURTL[Turret Light]
        LASER[Laser Sight]
        IR[IR Light]
        CANNON[Cannon]
        CAMERA[Camera]
        IRSENS[IR Sensors]
    end
    
    SETUP -->|Mission Upload| PARAMS
    PARAMS --> NAV
    NAV -->|Waypoints| PATH
    
    CAMERA -->|Video Feed| VISION
    VISION --> OBSTACLE
    VISION --> TARGET
    
    IRSENS -->|Proximity Data| SENSORS
    SENSORS -->|Obstacle Data| I2CS
    I2CS -->|Sensor Feedback| I2CM
    I2CM -->|Processed Data| OBSTACLE
    
    OBSTACLE -->|Avoidance Needed| DECISION
    TARGET -->|Target Detected| DECISION
    PATH -->|Movement Plan| DECISION
    
    DECISION -->|Integrated Commands| CMD
    CMD -->|Command Packets| I2CM
    I2CM -->|I2C Bus| I2CS
    
    I2CS --> MOTOR
    I2CS --> TURRET
    I2CS --> WEAPON
    
    MOTOR -->|Autonomous PWM| TRACKS
    TURRET -->|Autonomous PWM| TROT
    TURRET -->|Autonomous PWM| TELEV
    WEAPON -->|Autonomous Fire| CANNON
    WEAPON -->|Autonomous Control| LASER
    WEAPON -->|Autonomous Control| IR
    
    %% Emergency Override
    subgraph "Override Control"
        REMOTE[Remote Monitoring]
        OVERRIDE[Emergency Override]
    end
    
    VISION -->|Status Feed| REMOTE
    SENSORS -->|Telemetry| I2CS
    I2CS -->|System Status| I2CM
    I2CM -->|Status Data| REMOTE
    REMOTE -->|Emergency Commands| OVERRIDE
    OVERRIDE -->|Priority Commands| CMD
```

**Automatic Mode Key Features:**
- Fully autonomous operation with minimal human intervention
- Mission defined by GPS coordinates and parameters
- Real-time obstacle detection and avoidance
- Autonomous target identification, tracking, and engagement
- Decision-making hierarchy for conflict resolution
- Emergency override capability for safety

### 4.5 Deep Sleep Mode

```mermaid
flowchart TD
    subgraph "Turret Controller (Raspberry Pi)"
        SLEEP[Power Management]
        TIMER[Wake Timer]
        CHECK[Command Check]
        WAKE[Wake-up Logic]
        I2CM[I2C Master Interface]
    end
    
    subgraph "Hull Controller (Arduino)"
        I2CS[I2C Sleep Slave]
        LOWPWR[Low Power Mode]
        SENSOR[Essential Sensors]
    end
    
    subgraph "External Triggers"
        REMOTE[Remote Wake Command]
        MOTION[Motion Detection]
        SCHEDULE[Scheduled Wake]
    end
    
    subgraph "Physical Systems"
        BATT[Battery]
    end
    
    SLEEP -->|Power Down| I2CM
    I2CM -->|Sleep Command| I2CS
    I2CS --> LOWPWR
    LOWPWR -->|Minimal Power| SENSOR
    LOWPWR -->|Power Conservation| BATT
    
    TIMER -->|Periodic Wake| SLEEP
    SLEEP -->|Temporary Wake| CHECK
    CHECK -->|No Commands| SLEEP
    
    REMOTE -->|Wake Signal| WAKE
    MOTION -->|Movement Detected| SENSOR
    SENSOR -->|Wake Trigger| I2CS
    I2CS -->|Wake Notification| I2CM
    I2CM -->|Alert| WAKE
    SCHEDULE -->|Time Reached| TIMER
    TIMER -->|Scheduled Wake| WAKE
    
    WAKE -->|Full Power Up| I2CM
    I2CM -->|Wake Command| I2CS
    I2CS -->|System Restoration| LOWPWR
```

**Deep Sleep Mode Key Features:**
- Minimal power consumption for extended battery life
- Periodic wake cycles to check for commands
- Multiple wake trigger mechanisms:
  - Remote wake command
  - Motion detection
  - Scheduled wake times
- Fast transition to operational mode when required
- Only essential systems remain active

## 4.6 Mode Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> DeepSleep: Initial State
    
    DeepSleep --> LocalControl: Wake + PS3 Controller Connected
    DeepSleep --> RemoteControl: Wake + Web Connection
    
    LocalControl --> RemoteControl: Web Interface Connected
    RemoteControl --> LocalControl: PS3 Controller Connected
    
    LocalControl --> SemiAutoAim: Enable Auto-Aim
    LocalControl --> SemiAutoFire: Enable Auto-Fire
    RemoteControl --> SemiAutoAim: Enable Auto-Aim
    RemoteControl --> SemiAutoFire: Enable Auto-Fire
    
    SemiAutoAim --> SemiAutoFire: Enable Auto-Fire
    SemiAutoFire --> SemiAutoAim: Disable Auto-Fire
    
    SemiAutoAim --> AutomaticMode: Set GPS + Enable Full Auto
    SemiAutoFire --> AutomaticMode: Set GPS + Enable Full Auto
    
    AutomaticMode --> SemiAutoAim: Disable GPS Navigation
    AutomaticMode --> SemiAutoFire: Disable GPS Navigation
    
    LocalControl --> DeepSleep: Sleep Command / Inactivity
    RemoteControl --> DeepSleep: Sleep Command / Inactivity
    SemiAutoAim --> DeepSleep: Sleep Command / Inactivity
    SemiAutoFire --> DeepSleep: Sleep Command / Inactivity
    AutomaticMode --> DeepSleep: Mission Complete / Sleep Command
    
    state SemiAutoModes {
        SemiAutoAim
        SemiAutoFire
    }
    
    note right of DeepSleep
        Low power state
        Periodic wake-ups to check for commands
    end note
    
    note right of LocalControl
        PS3 controller direct input
        All functions manually controlled
    end note
    
    note right of RemoteControl
        Web interface control
        Video feedback to operator
    end note
    
    note right of SemiAutoAim
        Manual movement control
        Automatic turret aiming
        Manual firing control
    end note
    
    note right of SemiAutoFire
        Manual movement control
        Automatic target identification
        Automatic firing
    end note
    
    note right of AutomaticMode
        Autonomous navigation via GPS
        Autonomous target engagement
        Obstacle avoidance
    end note
```

## 4.7 Control Command Flow Table

| Operating Mode | Movement Control | Turret Control | Firing Control | Light Control |
|----------------|------------------|----------------|----------------|---------------|
| Local Control | Manual (PS3) | Manual (PS3) | Manual (PS3) | Manual (PS3) |
| Remote Control | Manual (Web) | Manual (Web) | Manual (Web) | Manual (Web) |
| Semi-Auto (Aim) | Manual (PS3/Web) | Automatic | Manual (PS3/Web) | Manual (PS3/Web) |
| Semi-Auto (Fire) | Manual (PS3/Web) | Automatic | Automatic | Manual (PS3/Web) |
| Automatic | Autonomous | Autonomous | Autonomous | Autonomous |
| Deep Sleep | Disabled | Disabled | Disabled | Disabled |
