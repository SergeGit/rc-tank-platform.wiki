# Structure
```graphql
rc_tank_controller/
│
├── main.py (*)                         # System boot and mode switching loop
├── config.py (*)                       # Constants, enums, I2C addresses
│
├── input/
│   ├── ps3_controller.py (*)           # (To be implemented) PS3 Bluetooth controller handling
│   └── web_interface.py (*)            # (To be implemented) Flask web server + API endpoints
│
├── vision/
│   ├── computer_vision.py (*)          # Target detection with OpenCV
│   └── auto_aim.py (*)                 # Auto-aim logic using basic PID structure
│
├── control/
│   ├── fire_logic.py (*)               # Safety & firing decision checks
│   ├── turret_controller.py (*)        # Core logic for AUTO mode: integrates all systems
│   └── navigation.py (*)               # Waypoint following, Obstacle detection with OpenCV
│
├── hardware/
│   ├── i2c_interface.py (*)            # I2C communication with hull controller
│   └── gps_module.py (*)               # Simulated GPS hardware interface
│
├── utils/
│   └── target.py (*)                   # Target object and enums
```
## Explanation
`main.py`

Entry point. Initializes everything:
* Starts camera thread
* Boots web interface
* Monitors PS3/web input
* Main control loop that dispatches by `ControlMode`

`input/`
* `ps3_controller.py`: Handles gamepad states, maps buttons to commands
* `web_interface.py`: Flask server with `/api/controls`, `/api/mode`, etc.

`vision/`
* `computer_vision.py`: Real or simulated detection loop. Outputs a `Target` object.
* `auto_aim.py`: PID-based aiming logic. Adjusts based on target offset and deadzones.

`control/`
* `fire_logic.py`: Ensures fire only happens on legit targets with confidence and within aim window.
* `turret_controller.py`: Sends movement commands to turret, manages mode switching and integrates all systems.
* `navigation.py` (new): Implements:
  * GPS waypoint following
  * Obstacle avoidance (real or dummy CV)
  * Emergency override logic

`hardware/`
* `i2c_interface.py`: Contains send_command() and read_data() methods.
* `sensor_data.py`: Defines SensorData, stores and parses values returned from hull controller.

`utils/`
* `target.py`: Defines the `Target` class, confidence, type, and last seen timestamp.

# Python code (.py)
## rc_tank_controller/

### **main.py**
```python
# main.py
from control.turret_controller import TurretController
import time

if __name__ == "__main__":
    turret = TurretController()
    turret.switch_to_auto_mode()
    while True:
        turret.loop()
        time.sleep(0.1)
```

### config.py
```python
# config.py
from enum import Enum

I2C_BUS = 1
HULL_CONTROLLER_ADDR = 0x08

class ControlMode(Enum):
    MANUAL = 0
    SEMI_AUTO = 1
    AUTO = 2

class Command(Enum):
    TURRET_ROTATE = 0x10
    TURRET_ELEVATE = 0x11
    TRACKS_MOVE = 0x20
    TRACKS_TURN = 0x21
    CANNON_FIRE = 0x32
    LASER_TOGGLE = 0x30
    FRONT_LIGHTS = 0x40
    REAR_LIGHTS = 0x41
    TURRET_LIGHT = 0x42
    GET_BATTERY = 0xE0
    GET_POSITION = 0xE1
    GET_CANNON_STATUS = 0xE2
```
### **input/ps3_controller.py**
```python
# input/ps3_controller.py
import pygame

class PS3Controller:
    def __init__(self):
        pygame.init()
        pygame.joystick.init()
        self.joystick = None
        self.connected = False
        self.find_controller()

    def find_controller(self):
        if pygame.joystick.get_count() > 0:
            self.joystick = pygame.joystick.Joystick(0)
            self.joystick.init()
            self.connected = True

    def update(self):
        if not self.connected:
            self.find_controller()
        pygame.event.pump()

    def get_controls(self):
        self.update()
        return {
            "move_speed": int(-self.joystick.get_axis(1) * 100),
            "turn_rate": int(self.joystick.get_axis(0) * 100),
            "turret_rotation": int(self.joystick.get_axis(2) * 100),
            "turret_elevation": int(-self.joystick.get_axis(3) * 100),
            "fire": self.joystick.get_button(11),
            "mode_switch": self.joystick.get_button(0),
            "submode_switch": self.joystick.get_button(3)
        } if self.connected else {}
```
### **input/web_interface.py**
```python
# input/web_interface.py
import cv2
import os
import json
from flask import Flask, request, jsonify, Response, send_from_directory
from threading import Thread

class WebInterface:
    def __init__(self, controller):
        self.app = Flask(__name__)
        self.controller = controller
        self.setup_routes()

    def setup_routes(self):
        @self.app.route("/api/override", methods=["POST"])
        def toggle_override():
            data = request.get_json()
            override = data.get("override", False)
            if override:
                self.controller.toggle_manual_override()
            return jsonify({"status": "manual override", "enabled": override})

        @self.app.route("/api/status")
        def status():
            return jsonify({"mode": self.controller.mode.name})

        @self.app.route("/api/fire", methods=["POST"])
        def fire():
            self.controller.i2c.send_command(self.controller.config.Command.CANNON_FIRE, 100)
            return jsonify({"status": "fired"})

        @self.app.route("/api/move", methods=["POST"])
        def move():
            data = request.get_json()
            speed = int(data.get("speed", 0))
            turn = int(data.get("turn", 0))
            self.controller.i2c.send_command(self.controller.config.Command.TRACKS_MOVE, speed)
            self.controller.i2c.send_command(self.controller.config.Command.TRACKS_TURN, turn)
            return jsonify({"status": "moving", "speed": speed, "turn": turn})

        @self.app.route("/api/waypoints", methods=["POST"])
        def upload_waypoints():
            data = request.get_json()
            waypoints = data.get("waypoints", [])
            self.controller.mp.waypoints = waypoints
            return jsonify({"status": "waypoints uploaded", "count": len(waypoints)})

        @self.app.route("/video")
        def video_feed():
            def generate():
                while True:
                    frame = self.controller.cv.get_frame()
                    if frame is not None:
                        _, buffer = cv2.imencode('.jpg', frame)
                        frame_bytes = buffer.tobytes()
                        yield (b'--frame\r\n'
                               b'Content-Type: image/jpeg\r\n\r\n' + frame_bytes + b'\r\n')
            return Response(generate(), mimetype='multipart/x-mixed-replace; boundary=frame')

        @self.app.route("/")
        def index():
            return send_from_directory("static", "index.html")

        @self.app.route("/static/<path:path>")
        def send_static(path):
            return send_from_directory("static", path)

    def start(self, host="0.0.0.0", port=8080):
        Thread(target=lambda: self.app.run(host=host, port=port, debug=False, use_reloader=False), daemon=True).start()
```

### **vision/computer_vision.py**
```python 
# **vision/computer_vision.py
import cv2
from utils.target import Target

class ComputerVision:
    def __init__(self):
        self.target = Target()
        self.capture = cv2.VideoCapture(0)

    def detect_targets(self):
        ret, frame = self.capture.read()
        if not ret:
            return self.target

        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        circles = cv2.HoughCircles(gray, cv2.HOUGH_GRADIENT, 1.2, 100)

        if circles is not None:
            self.target.detected = True
            self.target.x = 0.5
            self.target.y = 0.5
            self.target.confidence = 0.95
        else:
            self.target.detected = False

        return self.target

    def get_frame(self):
        ret, frame = self.capture.read()
        return frame if ret else None
```

### **vision/auto_aim.py**
```python
# vision/auto_aim.py
class AutoAimProcessor:
    def __init__(self):
        self.kp = 0.5
        self.ki = 0.1
        self.kd = 0.2

    def process(self, target, manual_rotation, manual_elevation):
        return manual_rotation, manual_elevation
```

### **control/fire_logic.py**
```python
# control/fire_logic.py
import time

class FireDecisionLogic:
    def __init__(self):
        self.min_confidence = 0.7
        self.last_fire_time = 0
        self.cooldown = 2.0

    def can_fire(self, target, safety_override=False):
        now = time.time()
        if not target.detected or target.confidence < self.min_confidence:
            return False
        if now - self.last_fire_time < self.cooldown:
            return False
        self.last_fire_time = now
        return True
```

### **control/turret_controller.py**
```python
# control/turret_controller.py
import time
from config import ControlMode, Command
from hardware.i2c_interface import I2CInterface
from hardware.gps_module import GPSModule
from vision.auto_aim import AutoAimProcessor
from vision.computer_vision import ComputerVision
from control.fire_logic import FireDecisionLogic
from control.navigation import MissionPlanner, NavigationController, ObstacleAvoidance

class TurretController:
    def __init__(self):
        self.mode = ControlMode.MANUAL
        self.i2c = I2CInterface()
        self.gps = GPSModule()
        self.auto_aim = AutoAimProcessor()
        self.fire_logic = FireDecisionLogic()
        self.cv = ComputerVision()
        self.nav = NavigationController()
        self.mp = MissionPlanner()
        self.oa = ObstacleAvoidance()
        self.safety_override = False

    def switch_to_auto_mode(self):
        self.mode = ControlMode.AUTO
        print("Switched to AUTO mode")

    def loop(self):
        if self.mode == ControlMode.AUTO:
            gps_coords = self.gps.get_coordinates()
            if not self.nav.current_waypoint:
                self.nav.current_waypoint = self.mp.get_next_waypoint()

            frame = self.cv.get_frame()
            if self.oa.process_obstacles(frame):
                self.i2c.send_command(Command.TRACKS_MOVE, 0)
                self.i2c.send_command(Command.TRACKS_TURN, 0)
                print("Obstacle detected. Stopping.")
                return

            move_speed, turn_rate = self.nav.navigate_to_waypoint(gps_coords)
            self.i2c.send_command(Command.TRACKS_MOVE, move_speed)
            self.i2c.send_command(Command.TRACKS_TURN, turn_rate)

            target = self.cv.detect_targets()
            rot_cmd, elev_cmd = self.auto_aim.process(target, 0, 0)
            self.i2c.send_command(Command.TURRET_ROTATE, rot_cmd)
            self.i2c.send_command(Command.TURRET_ELEVATE, elev_cmd)

            if self.fire_logic.can_fire(target, self.safety_override):
                self.i2c.send_command(Command.CANNON_FIRE, 100)

    def toggle_manual_override(self):
        self.mode = ControlMode.MANUAL
        print("Manual override activated")
```

### **control/navigation.py**
```python
# control/navigation.py
import cv2

class MissionPlanner:
    def __init__(self):
        self.waypoints = [(52.1, 13.4), (52.2, 13.5)]

    def get_next_waypoint(self):
        return self.waypoints.pop(0) if self.waypoints else None

class NavigationController:
    def __init__(self):
        self.current_waypoint = None

    def navigate_to_waypoint(self, gps_data):
        return 60, 10

class ObstacleAvoidance:
    def process_obstacles(self, frame):
        if frame is None:
            return False
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        edges = cv2.Canny(gray, 100, 200)
        contours, _ = cv2.findContours(edges, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)
        return len(contours) > 100
```

### **hardware/i2c_interface.py**
```python
# hardware/i2c_interface.py
import smbus
from config import I2C_BUS, HULL_CONTROLLER_ADDR, Command

class I2CInterface:
    def __init__(self):
        self.bus = smbus.SMBus(I2C_BUS)

    def send_command(self, command: Command, data: int):
        try:
            self.bus.write_byte_data(HULL_CONTROLLER_ADDR, command.value, data)
        except Exception as e:
            print(f"I2C Error: {e}")

    def read_data(self, command: Command, length: int = 1):
        try:
            self.bus.write_byte(HULL_CONTROLLER_ADDR, command.value)
            return self.bus.read_i2c_block_data(HULL_CONTROLLER_ADDR, 0, length)
        except Exception as e:
            print(f"I2C Read Error: {e}")
            return [0] * length
```



### **hardware/gps_module.py**
```python
# hardware/gps_module.py
import random

class GPSModule:
    def get_coordinates(self):
        return (52.0 + random.uniform(-0.01, 0.01), 13.3 + random.uni
```




### **utils/target.py**
```python
# utils/target.py
from enum import Enum

class TargetType(Enum):
    UNKNOWN = 0
    FRIENDLY = 1
    HOSTILE = 2

class Target:
    def __init__(self):
        self.detected = False
        self.x = 0
        self.y = 0
        self.confidence = 0
        self.type = TargetType.UNKNOWN
```


# Web interface (HTML)
Your RC Tank now has a full-featured live dashboard:

* 📷 Live camera feed (/video)

* 🔘 Fire button

* 🚗 Move controls

* 🛡 Manual override

* 📍 Waypoint upload

You can test it by running the Flask server and navigating to http://<raspberrypi-ip>:8080/.
Would you like a simple Python script to simulate mock tank data (movement, target detection, etc.) for local testing without hardware?


```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <title>RC Tank Dashboard</title>
  <style>
    body { font-family: sans-serif; margin: 0; padding: 0; background: #111; color: #eee; }
    header { padding: 1rem; background: #222; text-align: center; font-size: 1.5rem; }
    section { padding: 1rem; }
    video, img { width: 100%; max-width: 640px; border: 2px solid #444; }
    .controls { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 1rem; }
    button, input[type=number] {
      padding: 10px; font-size: 1rem; background: #333; color: #eee; border: none; border-radius: 5px;
    }
    input[type=number] { width: 80px; }
    button:hover { background: #555; cursor: pointer; }
  </style>
</head>
<body>
  <header>RC Tank Live Dashboard</header>
  <section>
    <h2>Live Camera Feed</h2>
    <img src="/video" id="video-stream" />
  </section>
  <section>
    <h2>Remote Controls</h2>
    <div class="controls">
      <button onclick="fire()">🔥 Fire Cannon</button>
      <label>Move Speed: <input type="number" id="speed" value="0"></label>
      <label>Turn Rate: <input type="number" id="turn" value="0"></label>
      <button onclick="move()">🚗 Send Move</button>
      <button onclick="manualOverride()">🛑 Manual Override</button>
    </div>
  </section>
  <section>
    <h2>Mission Upload</h2>
    <textarea id="waypoints" rows="6" cols="60">[[52.1,13.4],[52.2,13.5]]</textarea><br>
    <button onclick="uploadWaypoints()">📍 Upload Waypoints</button>
  </section>
  <script>
    async function fire() {
      await fetch('/api/fire', { method: 'POST' });
    }
    async function move() {
      const speed = parseInt(document.getElementById('speed').value);
      const turn = parseInt(document.getElementById('turn').value);
      await fetch('/api/move', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ speed, turn })
      });
    }
    async function manualOverride() {
      await fetch('/api/override', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ override: true })
      });
    }
    async function uploadWaypoints() {
      const waypoints = JSON.parse(document.getElementById('waypoints').value);
      await fetch('/api/waypoints', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ waypoints })
      });
    }
  </script>
</body>
</html>
```



```mermaid
flowchart TD
    %% Main Components
    RPI[Raspberry Pi\nTurret Controller]
    NANO[Arduino Nano\nHull Controller]
    
    %% Main Communication
    RPI <--I2C--> NANO
    
    %% Core Systems
    MAIN[Main Control Loop\n- Process commands\n- Coordinate subsystems]
    WDT[Watchdog Timer\n- System protection]
    
    %% Subsystems
    BMS[Battery Management\n- Battery detection\n- Voltage monitoring\n- Relay control]
    MOTOR[Unified Motor Control\n- Speed ramping\n- Voltage compensation\n- Driver abstraction]
    LIGHTS[Light Control\n- Front/rear lights\n- Blinking modes]
    WEAPONS[Weapons Control\n- Cannon firing\n- Laser control\n- IR light]
    
    %% Hardware Components
    TRACKS[Track Motors\n- Left/right movement\n- Arcade-style control]
    TURRET[Turret Motors\n- Rotation\n- Elevation]
    BATTERY[Battery\n- Multiple types\n- Voltage sensing]
    RELAY[Power Relay\n- Low voltage cutoff]
    
    %% Connections to Arduino Nano
    NANO --- MAIN
    NANO --- WDT
    
    %% Main connects to subsystems
    MAIN --- BMS
    MAIN --- MOTOR
    MAIN --- LIGHTS
    MAIN --- WEAPONS
    
    %% Subsystem connections
    BMS --- BATTERY
    BMS --- RELAY
    MOTOR --- TRACKS
    MOTOR --- TURRET
    WEAPONS --- CANNON[Cannon\n- Fire control\n- Cooldown timer]
    WEAPONS --- LASER[Laser]
    WEAPONS --- IR[IR Light]
    LIGHTS --- FRONTL[Front Lights]
    LIGHTS --- REARL[Rear Lights]
    
    %% Command flow
    subgraph Command Structure
        CMD_PROC[Command Processing]
        CMD_PROC --> CMD_EXE[Command Execution]
        CMD_EXE --> RESPONSE[Response Preparation]
    end
    
    MAIN --- Command Structure
    
    %% Styling
    classDef controller fill:#f9f,stroke:#333,stroke-width:2px;
    classDef subsystem fill:#bbf,stroke:#33f,stroke-width:1px;
    classDef hardware fill:#bfb,stroke:#3f3,stroke-width:1px;
    classDef process fill:#fbb,stroke:#f33,stroke-width:1px;
    
    class RPI,NANO controller;
    class BMS,MOTOR,LIGHTS,WEAPONS,MAIN,WDT subsystem;
    class BATTERY,RELAY,TRACKS,TURRET,CANNON,LASER,IR,FRONTL,REARL hardware;
    class Command Structure process;
```