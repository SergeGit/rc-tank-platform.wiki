# Code Organization Plan
I'll split the codebase into the following logical Python files:

* `main.py` - Main entry point that initializes and runs everything
* `hardware/i2c_interface.py` - I2C communication with the Hull Controller
* `hardware/sensor_manager.py` - Sensor data handling and processing
* `controllers/ps3_controller.py` - PS3 controller input handling
* `web/web_server.py` - Web interface for remote control
* `vision/computer_vision.py` - Computer vision for target detection
* `control/auto_aim.py` - Auto-aim processing logic
* `control/fire_decision.py` - Fire decision logic and safety
* `control/turret_controller.py` - Turret control logic
* `autonomous/mission_planner.py` - Mission planning for Auto mode
* `autonomous/navigation.py` - Navigation and path planning
* `autonomous/obstacle_avoidance.py` - Obstacle detection and avoidance
* `utils/enums.py` - Enum definitions
* `utils/data_types.py` - Data structures and DTOs

# Code map
## **main.py**
```python
#!/usr/bin/env python3
# RC Tank Main Program Entry Point

import time
import signal
import sys
from utils.enums import ControlMode
from control.turret_controller import TurretController
from autonomous.mission_planner import MissionPlanner
from autonomous.navigation import NavigationController

def signal_handler(sig, frame):
    """Handle Ctrl+C to gracefully shut down."""
    print("\nShutting down...")
    controller.running = False
    time.sleep(1)
    sys.exit(0)

if __name__ == "__main__":
    print("RC Tank Controller starting...")
    
    # Create main controller
    controller = TurretController()
    
    # Register signal handler for graceful shutdown
    signal.signal(signal.SIGINT, signal_handler)
    
    try:
        # Initialize all systems
        controller.initialize()
        
        # Start subsystems
        controller.start_web_server()
        controller.start_cv_system()
        
        # Create autonomous systems
        mission_planner = MissionPlanner(controller)
        nav_controller = NavigationController(controller, mission_planner)
        
        print("RC Tank Controller started. Press Ctrl+C to exit.")
        
        # Main control loop
        while controller.running:
            # Update controller inputs
            controller.ps3_controller.update()
            
            # Update sensor data
            controller.update_sensor_data()
            
            # Update computer vision target data
            controller.target = controller.cv_system.get_target()
            
            # Process control logic based on mode
            controller.process_controls()
            
            # Short sleep to prevent 100% CPU usage
            time.sleep(0.01)
            
    except Exception as e:
        print(f"Error in main loop: {e}")
    finally:
        # Clean shutdown
        print("Shutting down systems...")
        controller.running = False
        controller.cv_system.stop()
        print("Shutdown complete.")
```

## hardware
### **i2c_interface.py**
```python
import smbus
from typing import List
import struct
from utils.enums import Command

class I2CInterface:
    """Interface for I2C communication with Hull Controller."""
    
    def __init__(self, bus_number: int = 1, controller_address: int = 0x08):
        self.bus_number = bus_number
        self.controller_address = controller_address
        self.bus = None
        
        try:
            self.bus = smbus.SMBus(bus_number)
            print(f"I2C interface initialized on bus {bus_number}")
        except Exception as e:
            print(f"Error initializing I2C interface: {e}")
            print("Operating in simulation mode (no I2C)")
    
    def send_command(self, command: Command, data: int) -> bool:
        """
        Send a command to the Hull Controller via I2C.
        
        Args:
            command: Command enum
            data: Data value (0-255)
            
        Returns:
            Success status
        """
        if self.bus is None:
            # In simulation mode, just print the command
            print(f"SIMULATION: Sending command {command.name} with data {data}")
            return True
        
        try:
            self.bus.write_byte_data(self.controller_address, command.value, data)
            return True
        except Exception as e:
            print(f"I2C communication error: {e}")
            return False
    
    def read_data(self, command: Command, length: int = 1) -> List[int]:
        """
        Read data from the Hull Controller via I2C.
        
        Args:
            command: Command enum to request data
            length: Number of bytes to read
            
        Returns:
            List of bytes read
        """
        if self.bus is None:
            # In simulation mode, return dummy data
            print(f"SIMULATION: Reading {length} bytes for command {command.name}")
            return [0] * length
        
        try:
            # First send the command to request data
            self.bus.write_byte(self.controller_address, command.value)
            # Then read the response
            result = self.bus.read_i2c_block_data(self.controller_address, 0, length)
            return result
        except Exception as e:
            print(f"I2C read error: {e}")
            return [0] * length
    
    def close(self):
        """Close the I2C bus."""
        if self.bus is not None:
            try:
                self.bus.close()
                print("I2C interface closed")
            except Exception as e:
                print(f"Error closing I2C interface: {e}")
```

### **sensor_manager.py**
```python
import time
import struct
from typing import List, Dict, Any
from hardware.i2c_interface import I2CInterface
from utils.enums import Command
from utils.data_types import SensorData

class SensorManager:
    """Manager for sensor data collection and processing."""
    
    def __init__(self, i2c: I2CInterface):
        self.i2c = i2c
        self.sensor_data = SensorData()
        self.last_sensor_update = 0
        self.update_interval = 0.5  # 500ms update interval
    
    def update_sensor_data(self) -> SensorData:
        """
        Update sensor data from Hull Controller if needed.
        
        Returns:
            Updated SensorData object
        """
        current_time = time.time()
        
        # Only update if enough time has passed since the last update
        if current_time - self.last_sensor_update < self.update_interval:
            return self.sensor_data
        
        try:
            # Get battery voltage
            battery_data = self.i2c.read_data(Command.GET_BATTERY, 2)
            self.sensor_data.battery_voltage = struct.unpack('H', bytes(battery_data))[0] / 100.0
            self.sensor_data.battery_percent = min(100, max(0, int((self.sensor_data.battery_voltage - 10.5) / (12.6 - 10.5) * 100)))
            
            # Get position data
            position_data = self.i2c.read_data(Command.GET_POSITION, 3)
            self.sensor_data.hull_position = position_data[0]
            self.sensor_data.turret_rotation = position_data[1]
            self.sensor_data.turret_elevation = position_data[2]
            
            # Get cannon status
            cannon_data = self.i2c.read_data(Command.GET_CANNON_STATUS, 2)
            self.sensor_data.cannon_ready = cannon_data[0] == 1
            self.sensor_data.cannon_temperature = cannon_data[1]
            
            # Get GPS data (if available)
            gps_data = self.i2c.read_data(Command.GET_GPS, 16)
            if len(gps_data) >= 16:
                # Unpack the GPS data (format: float, float, float, float)
                lat, lon, alt, accuracy = struct.unpack('ffff', bytes(gps_data))
                self.sensor_data.gps_lat = lat
                self.sensor_data.gps_lon = lon
                self.sensor_data.gps_alt = alt
                self.sensor_data.gps_accuracy = accuracy
            
            self.sensor_data.last_update = current_time
            self.last_sensor_update = current_time
            
        except Exception as e:
            print(f"Error updating sensor data: {e}")
        
        return self.sensor_data
    
    def get_sensor_data(self) -> SensorData:
        """Get the current sensor data."""
        return self.sensor_data
    
    def get_battery_voltage(self) -> float:
        """Get the current battery voltage."""
        return self.sensor_data.battery_voltage
    
    def get_battery_percent(self) -> int:
        """Get the current battery percentage."""
        return self.sensor_data.battery_percent
    
    def get_gps_coordinates(self) -> tuple:
        """Get the current GPS coordinates (lat, lon, alt)."""
        return (self.sensor_data.gps_lat, self.sensor_data.gps_lon, self.sensor_data.gps_alt)
    
    def is_cannon_ready(self) -> bool:
        """Check if the cannon is ready to fire."""
        return self.sensor_data.cannon_ready
```

## Controllers
### **ps3_controller.py**
```python
import pygame
from typing import Dict, Any

class PS3Controller:
    """Class to handle PS3 controller input via Bluetooth."""
    
    def __init__(self):
        self.initialized = False
        try:
            pygame.init()
            pygame.joystick.init()
            self.initialized = True
        except Exception as e:
            print(f"Error initializing pygame: {e}")
        
        self.joystick = None
        self.connected = False
        self.button_states = {}
        self.axis_values = {}
        
    def find_controller(self):
        """Find and initialize the PS3 controller."""
        if not self.initialized:
            return False
            
        joystick_count = pygame.joystick.get_count()
        if joystick_count > 0:
            self.joystick = pygame.joystick.Joystick(0)
            self.joystick.init()
            self.connected = True
            print(f"Connected to controller: {self.joystick.get_name()}")
            return True
        return False
    
    def update(self):
        """Update controller state."""
        if not self.initialized:
            return
            
        if not self.connected:
            if not self.find_controller():
                return
        
        # Process PyGame events
        pygame.event.pump()
        
        # Get button states
        for i in range(self.joystick.get_numbuttons()):
            self.button_states[i] = self.joystick.get_button(i)
        
        # Get axis values
        for i in range(self.joystick.get_numaxes()):
            self.axis_values[i] = self.joystick.get_axis(i)
    
    def get_controls(self) -> Dict[str, Any]:
        """Get control inputs mapped for the tank."""
        if not self.connected:
            return {
                "move_speed": 0,
                "turn_rate": 0,
                "turret_rotation": 0,
                "turret_elevation": 0,
                "fire": False,
                "laser": False,
                "lights": False,
                "mode_switch": False,
                "submode_switch": False,
                "auto_mission_start": False,
                "auto_mission_abort": False
            }
        
        # Standard PS3 mapping (adjust if needed)
        # Left stick Y-axis: Forward/backward movement
        # Left stick X-axis: Turning
        # Right stick X-axis: Turret rotation
        # Right stick Y-axis: Turret elevation
        # R1: Fire
        # L1: Toggle laser
        # Triangle: Toggle lights
        # Select: Toggle mode (Manual -> Semi-Auto -> Auto)
        # Start: Toggle submode
        # Circle: Start auto mission
        # X: Abort auto mission
        
        return {
            "move_speed": -int(self.axis_values.get(1, 0) * 100),  # Invert Y axis
            "turn_rate": int(self.axis_values.get(0, 0) * 100),
            "turret_rotation": int(self.axis_values.get(2, 0) * 100),
            "turret_elevation": -int(self.axis_values.get(3, 0) * 100),  # Invert Y axis
            "fire": bool(self.button_states.get(11, 0)),  # R1
            "laser": bool(self.button_states.get(10, 0)),  # L1
            "lights": bool(self.button_states.get(12, 0)),  # Triangle
            "mode_switch": bool(self.button_states.get(0, 0)),  # Select
            "submode_switch": bool(self.button_states.get(3, 0)),  # Start
            "auto_mission_start": bool(self.button_states.get(13, 0)),  # Circle
            "auto_mission_abort": bool(self.button_states.get(14, 0))   # X
        }
    
    def shutdown(self):
        """Clean up pygame resources."""
        if self.initialized:
            pygame.joystick.quit()
            pygame.quit()
            print("PS3 controller interface shutdown")
```

## web
### **server.py**
```python
import threading
from typing import Dict, Any
from flask import Flask, render_template, request, jsonify
import socket
import logging
import json
import os

class WebServer:
    """Web server for remote control and monitoring."""
    
    def __init__(self, turret_controller):
        self.app = Flask(__name__)
        self.controller = turret_controller
        self.controls = {
            "move_speed": 0,
            "turn_rate": 0,
            "turret_rotation": 0,
            "turret_elevation": 0,
            "fire": False,
            "laser": False,
            "lights": False,
            "mode": "MANUAL",
            "submode": "AIM",
            "safety_override": False
        }
        
        # Mission controls
        self.mission_controls = {
            "start_mission": False,
            "abort_mission": False,
            "pause_mission": False,
            "resume_mission": False,
            "selected_mission": None
        }
        
        # Set up routes
        self._setup_routes()
        
        # Disable Flask logging except for errors
        log = logging.getLogger('werkzeug')
        log.setLevel(logging.ERROR)
    
    def _setup_routes(self):
        """Set up Flask routes."""
        
        @self.app.route('/')
        def index():
            # Get local IP address
            s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            try:
                s.connect(('10.255.255.255', 1))
                ip = s.getsockname()[0]
            except Exception:
                ip = '127.0.0.1'
            finally:
                s.close()
            
            return render_template('index.html', ip_address=ip)
        
        @self.app.route('/api/controls', methods=['GET', 'POST'])
        def api_controls():
            if request.method == 'POST':
                data = request.json
                self.controls.update(data)
                return jsonify({"status": "success"})
            else:
                return jsonify(self.controls)
        
        @self.app.route('/api/sensors')
        def api_sensors():
            return jsonify(self.controller.sensor_data.to_dict())
        
        @self.app.route('/api/target')
        def api_target():
            return jsonify(self.controller.target.to_dict())
        
        @self.app.route('/api/mode', methods=['POST'])
        def api_mode():
            data = request.json
            mode = data.get('mode', 'MANUAL')
            
            if mode == 'MANUAL':
                self.controller.switch_to_manual_mode()
            elif mode == 'SEMI_AUTO':
                self.controller.switch_to_semi_auto_mode()
            elif mode == 'AUTO':
                self.controller.switch_to_auto_mode()
            
            self.controls['mode'] = mode
            return jsonify({"status": "success", "mode": mode})
        
        @self.app.route('/api/submode', methods=['POST'])
        def api_submode():
            data = request.json
            submode = data.get('submode', 'AIM')
            
            if self.controls['mode'] == 'SEMI_AUTO':
                if submode == 'AIM':
                    self.controller.set_semi_auto_aim()
                elif submode == 'FIRE':
                    self.controller.set_semi_auto_fire()
                
                self.controls['submode'] = submode
                return jsonify({"status": "success", "submode": submode})
            elif self.controls['mode'] == 'AUTO':
                if submode == 'PATROL':
                    self.controller.set_auto_patrol()
                elif submode == 'PURSUIT':
                    self.controller.set_auto_pursuit()
                elif submode == 'RETURN_HOME':
                    self.controller.set_auto_return_home()
                    
                self.controls['submode'] = submode
                return jsonify({"status": "success", "submode": submode})
            else:
                return jsonify({"status": "error", "message": "Invalid mode for submode change"})
        
        @self.app.route('/api/safety_override', methods=['POST'])
        def api_safety_override():
            data = request.json
            override = data.get('override', False)
            self.controls['safety_override'] = override
            return jsonify({"status": "success", "override": override})
        
        @self.app.route('/api/missions', methods=['GET'])
        def api_missions():
            missions = self.controller.mission_planner.get_available_missions()
            return jsonify(missions)
        
        @self.app.route('/api/mission/current', methods=['GET'])
        def api_current_mission():
            current_mission = self.controller.mission_planner.get_current_mission()
            if current_mission:
                return jsonify(current_mission.to_dict())
            else:
                return jsonify({"status": "No active mission"})
        
        @self.app.route('/api/mission/control', methods=['POST'])
        def api_mission_control():
            data = request.json
            action = data.get('action')
            mission_id = data.get('mission_id')
            
            if action == 'start':
                success = self.controller.mission_planner.start_mission(mission_id)
                return jsonify({"status": "success" if success else "error"})
            elif action == 'abort':
                self.controller.mission_planner.abort_mission()
                return jsonify({"status": "success"})
            elif action == 'pause':
                self.controller.mission_planner.pause_mission()
                return jsonify({"status": "success"})
            elif action == 'resume':
                self.controller.mission_planner.resume_mission()
                return jsonify({"status": "success"})
            else:
                return jsonify({"status": "error", "message": "Invalid action"})
        
        @self.app.route('/api/mission/create', methods=['POST'])
        def api_create_mission():
            data = request.json
            success = self.controller.mission_planner.create_mission(data)
            return jsonify({"status": "success" if success else "error"})
        
        @self.app.route('/api/navigation/status', methods=['GET'])
        def api_navigation_status():
            status = self.controller.navigation_controller.get_status()
            return jsonify(status)
    
    def start(self, host='0.0.0.0', port=8080):
        """Start the web server in a separate thread."""
        threading.Thread(target=lambda: self.app.run(host=host, port=port, debug=False, threaded=True), daemon=True).start()
        print(f"Web server started at http://{host}:{port}")
    
    def get_controls
```

## vision

## control

## autonomous

## utils
### **enums.py**
```python
import enum

# Define state enums
class ControlMode(enum.Enum):
    MANUAL = 0
    SEMI_AUTO = 1
    AUTO = 2

class ManualSubMode(enum.Enum):
    REMOTE_CONTROL = 0
    LOCAL_CONTROL = 1

class SemiAutoSubMode(enum.Enum):
    AIM = 0
    FIRE = 1

class AutoSubMode(enum.Enum):
    PATROL = 0
    PURSUIT = 1
    RETURN_HOME = 2

# I2C communication constants
# Command codes for Hull Controller
class Command(enum.Enum):
    # Turret commands
    TURRET_ROTATE = 0x10  # Data: angle or speed (-100 to 100)
    TURRET_ELEVATE = 0x11  # Data: angle or speed (-100 to 100)
    
    # Track commands
    TRACKS_MOVE = 0x20  # Data: speed (-100 to 100)
    TRACKS_TURN = 0x21  # Data: turn rate (-100 to 100)
    
    # Weapon commands
    LASER_TOGGLE = 0x30  # Data: 0=off, 1=on
    IR_TOGGLE = 0x31     # Data: 0=off, 1=on
    CANNON_FIRE = 0x32   # Data: fire duration in ms
    
    # Light commands
    FRONT_LIGHTS = 0x40  # Data: 0=off, 1=on
    REAR_LIGHTS = 0x41   # Data: 0=off, 1=on
    TURRET_LIGHT = 0x42  # Data: 0=off, 1=on
    
    # Sensor commands
    GET_BATTERY = 0xE0   # Request battery voltage
    GET_POSITION = 0xE1  # Request position data
    GET_CANNON_STATUS = 0xE2  # Request cannon status
    GET_GPS = 0xE3       # Request GPS coordinates
    GET_ALL_SENSORS = 0xEF  # Request all sensor data
    
    # Mode commands
    GET_STATUS = 0xF0    # Request status from hull controller

# Target classification types
class TargetType(enum.Enum):
    UNKNOWN = 0
    FRIENDLY = 1
    HOSTILE = 2
    NEUTRAL = 3

# Mission status types
class MissionStatus(enum.Enum):
    INACTIVE = 0
    ACTIVE = 1
    PAUSED = 2
    COMPLETED = 3
    ABORTED = 4

# Navigation status types
class NavigationStatus(enum.Enum):
    IDLE = 0
    MOVING = 1
    TURNING = 2
    AVOIDING = 3
    STUCK = 4
```

### **data_types.py**
```python
from typing import Dict, Any, List, Tuple, Optional
import time
from utils.enums import TargetType, MissionStatus

# DTO (Data Transfer Object) for sensor feedback
class SensorData:
    def __init__(self):
        self.battery_voltage = 0.0
        self.battery_percent = 0
        self.hull_position = 0  # Degrees (0-359)
        self.turret_rotation = 0  # Degrees (0-359)
        self.turret_elevation = 0  # Degrees (0-90)
        self.cannon_ready = True
        self.cannon_temperature = 0  # Degrees C
        self.gps_lat = 0.0  # Latitude
        self.gps_lon = 0.0  # Longitude
        self.gps_alt = 0.0  # Altitude
        self.gps_accuracy = 0.0  # Accuracy in meters
        self.last_update = 0  # timestamp
    
    def to_dict(self) -> Dict[str, Any]:
        """Convert sensor data to dictionary for web interface."""
        return {
            "battery": {
                "voltage": self.battery_voltage,
                "percent": self.battery_percent
            },
            "position": {
                "hull": self.hull_position,
                "rotation": self.turret_rotation,
                "elevation": self.turret_elevation
            },
            "gps": {
                "lat": self.gps_lat,
                "lon": self.gps_lon,
                "alt": self.gps_alt,
                "accuracy": self.gps_accuracy
            },
            "cannon": {
                "ready": self.cannon_ready,
                "temperature": self.cannon_temperature
            },
            "timestamp": self.last_update
        }

# Target data structure
class Target:
    def __init__(self):
        self.detected = False
        self.x = 0  # X position in image (0-1)
        self.y = 0  # Y position in image (0-1)
        self.distance = 0  # Estimated distance in cm
        self.size = 0  # Size of target in pixels
        self.type = TargetType.UNKNOWN
        self.confidence = 0.0  # Detection confidence (0-1)
        self.tracking_id = None  # Unique ID for tracking
        self.last_seen = 0  # timestamp
    
    def to_dict(self) -> Dict[str, Any]:
        """Convert target data to dictionary for web interface."""
        return {
            "detected": self.detected,
            "position": {
                "x": self.x,
                "y": self.y,
                "distance": self.distance
            },
            "size": self.size,
            "type": self.type.name if self.detected else "NONE",
            "confidence": self.confidence,
            "last_seen": self.last_seen
        }

# GPS Waypoint class
class Waypoint:
    def __init__(self, lat: float, lon: float, alt: float = 0, 
                 action: str = "PASS", radius: float = 2.0, 
                 name: str = ""):
        self.lat = lat
        self.lon = lon
        self.alt = alt
        self.action = action  # PASS, STOP, SCAN, PATROL
        self.radius = radius  # Acceptance radius in meters
        self.name = name  # Optional waypoint name
        self.reached = False
        self.arrival_time = None

    def to_dict(self) -> Dict[str, Any]:
        """Convert waypoint to dictionary for web interface."""
        return {
            "position": {
                "lat": self.lat,
                "lon": self.lon,
                "alt": self.alt
            },
            "action": self.action,
            "radius": self.radius,
            "name": self.name,
            "reached": self.reached,
            "arrival_time": self.arrival_time
        }

# Obstacle data structure
class Obstacle:
    def __init__(self):
        self.x = 0  # X position relative to tank (cm)
        self.y = 0  # Y position relative to tank (cm)
        self.width = 0  # Width of obstacle (cm)
        self.height = 0  # Height of obstacle (cm)
        self.confidence = 0.0  # Detection confidence (0-1)
        self.last_seen = 0  # timestamp
        self.is_static = False  # Is this a static or moving obstacle?

# Mission data structure
class Mission:
    def __init__(self, name: str = "New Mission"):
        self.name = name
        self.waypoints: List[Waypoint] = []
        self.current_waypoint_index = 0
        self.status = MissionStatus.INACTIVE
        self.start_time = None
        self.end_time = None
        self.is_looped = False  # Whether to loop back to first waypoint
        self.auto_engage = False  # Whether to engage targets automatically
    
    def start(self):
        """Start the mission."""
        self.status = MissionStatus.ACTIVE
        self.start_time = time.time()
        self.current_waypoint_index = 0
        for waypoint in self.waypoints:
            waypoint.reached = False
            waypoint.arrival_time = None
    
    def pause(self):
        """Pause the mission."""
        self.status = MissionStatus.PAUSED
    
    def resume(self):
        """Resume the mission."""
        self.status = MissionStatus.ACTIVE
    
    def complete(self):
        """Mark the mission as completed."""
        self.status = MissionStatus.COMPLETED
        self.end_time = time.time()
    
    def abort(self):
        """Abort the mission."""
        self.status = MissionStatus.ABORTED
        self.end_time = time.time()
    
    def get_current_waypoint(self) -> Optional[Waypoint]:
        """Get the current waypoint."""
        if 0 <= self.current_waypoint_index < len(self.waypoints):
            return self.waypoints[self.current_waypoint_index]
        return None
    
    def next_waypoint(self) -> Optional[Waypoint]:
        """Move to the next waypoint and return it."""
        if self.current_waypoint_index < len(self.waypoints) - 1:
            self.current_waypoint_index += 1
            return self.waypoints[self.current_waypoint_index]
        elif self.is_looped and len(self.waypoints) > 0:
            self.current_waypoint_index = 0
            return self.waypoints[0]
        else:
            self.complete()
            return None
    
    def to_dict(self) -> Dict[str, Any]:
        """Convert mission to dictionary for web interface."""
        return {
            "name": self.name,
            "status": self.status.name,
            "waypoints": [w.to_dict() for w in self.waypoints],
            "current_waypoint": self.current_waypoint_index,
            "is_looped": self.is_looped,
            "auto_engage": self.auto_engage,
            "start_time": self.start_time,
            "end_time": self.end_time
        }
```

