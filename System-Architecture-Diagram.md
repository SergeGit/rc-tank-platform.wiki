# System Architecture Diagram

```mermaid
---
config:
  theme: base
  look: neo
  layout: dagre
---
flowchart TD
    subgraph UserInterfaces["User Interfaces"]
        PS3["PS3 Controller (Bluetooth)"]
        WEB["Web Interface (TCP/IP)"]
    end

    subgraph TurretController["Raspberry Pi - Turret Controller"]
        BT["Bluetooth Receiver"]
        UIP["User Input Processor"]
        CV["Computer Vision System"]
        AA["Auto-Aim Processor"]
        FDL["Fire Decision Logic"]
        I2CM["I²C Master Interface"]
        WEBIF["Web Server"]
        MODE["Mode Manager"]
    end

    subgraph HullController["Arduino Nano - Hull Controller"]
        I2CS["I²C Slave Interface"]
        TRACKS["Track Motor Control"]
        TURRET["Turret Rotation/Elevation"]
        WEAPONS["Weapon Systems (Cannon, Laser, IR)"]
        LIGHTS["Lighting Control"]
        BMS["Battery Management System"]
        SENSORS["Sensor Inputs"]
    end

    subgraph PhysicalSystems["Physical Systems"]
        MOTORS["Track Motors"]
        CANNON[Cannon Mechanism]
        LIGHT[Lights]
        BATTERY[Battery Pack]
        CAMERA[Camera Module]
    end

    %% Data & Control Flows
    PS3 -- Bluetooth Commands --> BT
    WEB -- Web Controls --> WEBIF
    BT -- Input Mapping --> UIP
    WEBIF -- Remote Input --> UIP
    UIP -- Processed Commands --> MODE
    MODE -- Operational State --> I2CM
    CV -- Target Data --> AA
    AA -- Aimed Commands --> FDL
    FDL -- Fire Command --> I2CM

    %% I2C Communication Layer
    I2CM <-- I²C Bus --> I2CS

    %% Hull Controller to Physical Layer
    I2CS --> TRACKS
    I2CS --> TURRET
    I2CS --> WEAPONS
    I2CS --> LIGHTS
    I2CS --> BMS

    %% Hardware Outputs
    TRACKS -- PWM --> MOTORS
    TURRET -- DC Motor --> CANNON
    WEAPONS -- Trigger --> CANNON
    LIGHTS -- ON/OFF --> LIGHT
    BMS -- Power Supply --> BATTERY

    %% Feedback Paths
    SENSORS -- Telemetry Data --> I2CS
    I2CS -- Status & Measurements --> I2CM
    I2CM -- Telemetry --> WEBIF
    CV -- Video Stream --> WEBIF

```

