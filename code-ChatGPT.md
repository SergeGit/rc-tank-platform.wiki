# Structure
```
rc_tank_controller/
│
├── main.py                          # System boot and mode switching loop
├── config.py                        # Constants, enums, I2C addresses
│
├── input/
│   ├── ps3_controller.py            # (To be implemented) PS3 Bluetooth controller handling
│   └── web_interface.py             # (To be implemented) Flask web server + API endpoints
│
├── vision/
│   ├── computer_vision.py           # Target detection with OpenCV
│   └── auto_aim.py                  # Auto-aim logic using basic PID structure
│
├── control/
│   ├── fire_logic.py                # Safety & firing decision checks
│   ├── turret_controller.py         # Core logic for AUTO mode: integrates all systems
│   └── navigation.py                # Waypoint following, Obstacle detection with OpenCV
│
├── hardware/
│   ├── i2c_interface.py             # I2C communication with hull controller
│   └── gps_module.py                # Simulated GPS hardware interface
│
├── utils/
│   └── target.py                    # Target object and enums
```




# Web interface (HTML)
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