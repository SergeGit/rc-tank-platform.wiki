# Introduction
For the Rpi the following steps will be done.

- [x] Install Raspbian
- [x] SSH into Pi3
- [x] Remote tunnel via VS code
- [x] Install UV-Python
- [x] Set up PS3 controller
- [ ] I2C communication to Arduino

# Raspbian (OS) installation
## OS installation via SD card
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
$ ssh sjersj@Pi3.local
$ ssh sjersj@192.168.5.55
```

## Remote tunnel VS code
Tunneling via VS code is very straightforward. This is just like a normal SSH connect and on the Pi3, the code folder is set up in the explorer.

# Set up Python
## Installation virtual environment `venv`
On the Raspberry Pi, the `picamera2` package does not install using `uv` or `pip`. The `picamera2` package is already [pre-installed](https://forums.raspberrypi.com/viewtopic.php?t=367558) in all Raspberry Pi OS images, such that installing a virtual environment _with system packages_, will have the system wide (already installed) version of the `picamera2`.

| Step                              | Script                                          |
| ----------------------------------| ----------------------------------------------- |
| Create virtual environment `venv` | `$ python3 -m venv venv/`                       |
| Activate environment `venv`       | `$ source venv/bin/activate`                    |
| Deactivate environment `venv`     | `(venv) $ deactivate`                           |
| Install packages                  | `(venv) $ python -m pip install <package-name>` |
| Remove environment `venv`         | `$ rm -R /venv` |

Install the packages:
```
opencv-contrib-python
pygame
```



## Installation `uv` python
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
The setting up of the PS3 controller through bluetooth is via these [link1](https://pimylifeup.com/raspberry-pi-playstation-controllers/), [link2](https://github.com/fernandorpardo/PlayStation-3-Controller-for-Raspberry).

## Preparing PS3 controller to connect to the Raspberry Pi
An update of the OS results in a PIN asked for connecting a Bluetooth connection of the controller. This is not possible for the gamepads and a workaround is necessary. 

**[[workaround](https://bugs.launchpad.net/ubuntu/+source/bluez/+bug/2045931)]**
1. Open the file `/etc/bluetooth/input.conf`, set part `ClassicBondedOnly=false` and save
2. Run: `systemctl restart bluetooth` # or `reboot`

**Update the Raspberry Pi.**

```bash
sudo apt update
sudo apt upgrade
```
**Install USB library** that will be compiled in the sixpair software. The package `libusb-dev` is for programs to interact with USB devices.

```bash
sudo apt install libusb-dev
```
**Download** the `sixpair` code and make a folder for it.
```bash
$ mkdir ~/sixpair
$ cd ~/sixpair
$ wget http://www.pabr.org/sixlinux/sixpair.c
``` 

Compile the downloaded `sixpair.c` code, using the command:

```bash
$ gcc -o sixpair sixpair.c -lusb
```
**Execute** the compiled `sixpair` with the PS3 Controller plugged into a USB port.
```bash
$ sudo ~/sixpair/sixpair
Current Bluetooth master: b8:27:eb:af:bf:30
Setting master bd_addr to b8:27:eb:af:bf:30
```
## Using bluetoothctl to connect PS3 controller
Disconnect the PS3 controller from the USB and start up the Bluetooth configuration tool

```bash
$ sudo bluetoothctl
Agent registered
[bluetooth]#
```
Enable and configure the agent

```bash
[bluetooth]# agent on
[bluetooth]# default-agent
[bluetooth]# power on
[bluetooth]# discoverable on
[bluetooth]# pairable on
```

Scan for bluetooth devices
```bash
[bluetooth]# scan on
[CHG] Controller B8:27:EB:AF:BF:30 Discovering: yes
[CHG] Device 00:06:F7:4F:F2:B1 Connected: yes
```
Any Bluetooth device in the area will start showing up in your command line. Only look for the PS3 controller which shows up when pressing the `PS` button. If a PIN is requested, try `0000`.

![Connect PS3 controller](https://github.com/user-attachments/assets/3d1c6a45-9d79-4693-b9c1-c1c06eb21bc6)

With the MAC adress known, it is necessary to `connect` and `trust` the PS3 controller as a Bluetooth device. After a succesful connection and trust procedure, quit the Bluetooth controller and reboot the RPi. 

```bash
[bluetooth]# connect 00:06:F7:4F:F2:B1
Attempting to connect to 00:06:F7:4F:F2:B1
[CHG] Device 00:06:F7:4F:F2:B1 Connected: yes
[Sony PLAYSTATION(R)3 Controller]# trust 00:06:F7:4F:F2:B1
Changing 00:06:F7:4F:F2:B1 trust succeeded
[Sony PLAYSTATION(R)3 Controller]# quit
$ sudo reboot
```
With the Raspberry Pi now restarted, press the PS button on your controller to test the connection between it and the Raspberry Pi.

The LED’s on the controller should briefly flash as it connects, afterward however if everything has worked correctly only one LED should remain lit on the controller.


# Access Controller Inputs in Python
To access the inputs of the paired bluetooth connected controller the libraries of `python3-pygame` or `evdev` can be used.
The `evdev`allows for low-level acces of the controller.

**Install the packages**

```bash
sudo apt install joystick  python3-evdev
sudo apt install python3-pygame
```

Find the correct device `/dev/input/js0`, run:
```bash
$ ls /dev/input/
by-path/ event0   event1   event2   event3   js0      mice
```




# Raspberry pi zero W

Set usb connection

![Pi Zero setup](https://github.com/user-attachments/assets/dddad484-747c-4588-9818-f580b95b0eb9)

Connect either via USB or via Wifi:

```bash
$ ssh piTank2.local
$ ssh sjersj@192.168.5.59
```





# Pinout
![image](https://user-images.githubusercontent.com/22202747/230927301-bf5023d0-ac04-4f27-b386-09dd116f432e.png)
