# Introduction
For the Rpi the following steps will be done.

- [x] Install Raspbian
- [x] SSH into Pi3
- [x] Remote tunnel via VS code
- [x] Install UV-Python
- [ ] Set up PS3 controller
- [ ] I2C communication to Arduino

# Installation & setup
## OS installation
Set up the the SD card of the raspberry pi with an OS using the `Raspberry Pi Imager` software.
The settings that can be put in are:
* Hostname
* Username & password
* Wireless settings
 
![Setup OS](https://github.com/user-attachments/assets/f6adc9ab-0255-416e-a09e-678e76d72caf)

## SSH to Raspberry Pi (via Wi-Fi)

The Raspbery Pi 3 does not allow for the direct USB connection as for the Raspberry Pi zero and zero W.
Connecting can best be done via Wifi via the command:

```bash
$ ssh Pi3.local
$ ssh sjersj@192.168.5.55
```

## Remote tunnel VS code
Tunneling vis VS code is very straightforward. This is just like a normal SSH connect and on the Pi3, the code folder is set up in the explorer.

## Install uv python
### Enable Snap store
We can install uv from the snapstore on Raspbian. 

First we have to enable SNAPD
```ps
sudo apt update
sudo apt install snapd
sudo reboot
sudo snap install snap
```

### Install uv
After which we install uv using the command:
```
sudo snap install astral-uv --classic
```
### Set up Python project
To install the latest Python version in project:
```ps
uv init RC-tank
cd RC-tank
```

The following structure is created in `RC-tank`:
```ps
.
├── .python-version
├── README.md
├── main.py
└── pyproject.toml
```

Run with `uv run`:
```bash
uv run main.py
``` 

# Set up PS3 controller


# Raspberry Nano
Connect either via USB or via Wifi:

```bash
$ ssh piTank.local
$ ssh piTank@192.168.5.x
```





# Pinout
![image](https://user-images.githubusercontent.com/22202747/230927301-bf5023d0-ac04-4f27-b386-09dd116f432e.png)
