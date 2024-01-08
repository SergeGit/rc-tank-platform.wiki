# TODO

- [ ] Follow instructions of PS3 install according to [this](https://pimylifeup.com/raspberry-pi-playstation-controllers/) link
- [ ] Update the PS class object to similar as [previous](https://github.com/SergeGit/rc-tank-platform/blob/main/Testing/Python/PS3Controller/ps3_lib.py)
- [ ] Add Threading to PS3 control as show in this [example](https://github.com/CS326-PiTank/pitank/blob/main/Stream_publisher.py)

```
**ChatGPT**
Joystick Initialization:
The code waits for the joystick to connect in the __init__ method. It might be better to move this logic to a separate function and call it when needed, allowing you to handle joystick reconnections if they occur.

Consider Threaded Approach:
If you want to implement more complex logic or need to run multiple tasks concurrently (e.g., joystick reading and turret control), you might consider using threads. Pygame can sometimes be blocking, and threading can help with responsiveness.
```

# Links 
* [PS4 controller](https://github.com/frankyrumple/pitank/blob/main/pitank.py) and [module](https://pypi.org/project/pyPS4Controller/)

https://github.com/CS326-PiTank/pitank/blob/main/controller.py
https://gist.github.com/effedebe/6cae2a5849923fb373ab749594b9ed50

# Layout
* [Layout](https://wiki.ros.org/ps3joy)
* [Button mapping](https://github.com/balthisar/cncjs-pendant-gamepad)


```c
// note on plain values:
// buttons are either 0 or 1
// button axes go from 0 to -1
// stick axes go from 0 to +/-1

self.a_joystick_left_x = button_analog[0]
self.a_joystick_left_y = button_analog[1]
self.a_joystick_right_x = button_analog[3]
self.a_joystick_right_y = button_analog[4]
self.a_joystick_L2 = button_analog[2]
self.a_joystick_R2 = button_analog[5]

self.cross = button_state[0]
self.circle = button_state[1]
self.triangle = button_state[2]
self.square = button_state[3]
self.l1 = button_state[4]
self.r1 = button_state[5]
self.l2 = button_state[6]
self.r2 = button_state[7]
self.select = button_state[8]
self.start = button_state[9]
self.ps = button_state[10]
self.l3 = button_state[11]
self.r3 = button_state[12]
self.up = button_state[13]
self.down = button_state[14]
self.left = button_state[15]
self.right = button_state[16]
```
# Set up 
Setting up PS3 Six-Axis controller
https://pythonhosted.org/triangula/sixaxis.html
https://pimylifeup.com/raspberry-pi-playstation-controllers/

## Bluetooth - PS3 SixAxis controller 
### Installation
You’ll need to install some packages on your Pi first, and enable the bluetooth services:
```bash
pi@piTank ~ $ sudo apt-get install bluetooth libbluetooth3 libusb-dev
pi@piTank ~ $ sudo systemctl enable bluetooth.service
```
You also need to add the default user `pi` to the bluetooth group:
```bash
pi@piTank ~ $ sudo usermod -G bluetooth -a pi
```
You must now **power cycle** your Pi. Pull the power, wait a few seconds and reconnect. 

### Pairing
Get and build the command line pairing tool:
```bash
pi@piTank ~ $ wget http://www.pabr.org/sixlinux/sixpair.c
pi@piTank ~ $ gcc -o sixpair sixpair.c -lusb
```
For the first pairing, the controller should receive the bluetooth address of the Raspberry Pi. This is achieved by connect the controller to your Pi with a mini-USB cable. The `sixpair` command, run as `root`, updates the controller’s bluetooth master address:
```bash
pi@piTank ~ $ sudo ./sixpair
Current Bluetooth master: b8:27:eb:af:bf:30
Setting master bd_addr to b8:27:eb:af:bf:30
```
You should see a message indicating that the bluetooth master address on the controller has been changed (you can specify the address to which it should change, the default with no arguments is to use the first installed bluetooth adapter. 

Next we need to configure the bluetooth software on the Pi to accept connections from the controller.
Disconnect controller from USB port, and run the `bluetoothctl` command:
```bash
pi@piTank ~ $ bluetoothctl
[NEW] Controller 5C:F3:70:66:5C:E2 raspberrypi [default]
... (other messages may appear here if you have other bluetooth hardware)
```
```bash
pi@piTank:~ $ sudo bluetoothctl
Agent registered
[CHG] Device 00:06:F7:4F:F2:B1 UUIDs: 00001124-0000-1000-8000-00805f9b34fb
[CHG] Device 00:06:F7:4F:F2:B1 UUIDs: 00001200-0000-1000-8000-00805f9b34fb
```
Now re-connect controller with the USB cable. You should see messages in the terminal indicating that something has connected.

Type `devices` in the terminal. You will see a list of possible devices, including at least your SixAxis controller. You need to take note of the MAC address of the controller for the next step:

```bash
[bluetooth]# devices
Device 00:06:F7:4F:F2:B1 Sony PLAYSTATION(R)3 Controller
```
Type `agent on` and then `Trust MAC`, replacing MAC with the MAC address you noted in the previous step (they won’t be the same as mine!). Quit the tool once you’re done.
```bash
[bluetooth]# discoverable on
Changing discoverable on succeeded
[bluetooth]# agent on
Agent registered
[bluetooth]# trust 00:06:F7:4F:F2:B1
Changing 00:06:F7:4F:F2:B1 trust succeeded
[bluetooth]# quit
```
Disconnect your controller, you should now be able to connect wirelessly. To check this, first list everything in `/dev/input`:
```bash
pi@raspberrypi ~ $ ls /dev/input
mice
```
Now press the PS button, the lights on the front of the controller should flash for a couple of seconds then stop, leaving a single light on. If you now look again at the contents of `/dev/input` you should see a new device, probably called something like `js0`:
```bash
pi@raspberrypi ~ $ ls /dev/input
mice
```
> This step is not working on the `Raspberry Pi Zero W`


If a new device has appeared here then congratulations, you have successfully paired your dongle and SixAxis controller. This will persist across reboots, so from now on you can just connect by pressing the PS button on the controller. Pressing and holding this button will shut the controller down - at the moment there’s no timeout so be sure to turn the controller off when you’re not going to be using it for a while.

## Wired PS3 controller
Connecting the PS3 controller to the Raspberry Pi has it charging the PS3 controller. The controller is already detected and can be seen in the devices as: 
```bash
pi@piTank:~/code/PS3control $ ls /dev/input
by-id  by-path  event0  event1  js0  mice
```

While charging, the PS3 controller lights are blinking. This however means that the controller is not connected. Pressing the `PS3`button should see the controller light `1` stay on. The controller will have events available.

# Functions
## Examples
Add class object interface for PS3 controller as in [link](https://stackoverflow.com/questions/62568024/pygame-raspberrypi-3b-with-a-ps3-controller)


Get the PS3 controller battery level:
```bash
pi@piTank:~ $ cat "/sys/class/power_supply/sony_controller_battery_00:06:f7:4f:f2:b1/capacity"
100
```
# Code
**Test1_ButtonpressController.py**
```python
import pygame
import sys
import os

os.environ["SDL_AUDIODRIVER"] = "dsp"
os.environ["DISPLAY"] = ":0"                 #Headerless setup

def main():
    pygame.init()
    pygame.joystick.init()

    try:
        joystick = pygame.joystick.Joystick(0)
        joystick.init()
        print(f"Initialized Joystick: {joystick.get_name()}")

        while True:
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit()
                    sys.exit()

                if event.type == pygame.JOYBUTTONDOWN:
                    print(f"Button {event.button} pressed")

#                if event.type == pygame.JOYBUTTONUP:
#                    print(f"Button {event.button} released")

    except KeyboardInterrupt:
        print("Program terminated by user.")

    finally:
        pygame.quit()

if __name__ == "__main__":
    main()
```

**Test2_ClassController.py**
```python
#!/usr/bin/env python
########################################################################
# This is the library to read values from PS3 Dualshock 3 controller
#
# History
# ------------------------------------------------
# Author        Date            Comments
# Serge B       07 Aug 20       Initial Authoring
#
# Dependencies- pygame
# Pairing the controller using bluetooth
# http://booting-rpi.blogspot.ro/2012/08/dualshock-3-and-raspberry-pi.html
# PS3 Key configuration http://wiki.ros.org/ps3joy
#
# Key values can be obtained by creating a ps3 object and calling update() regularly
########################################################################

import pygame, os, sys, time

os.environ["SDL_AUDIODRIVER"] = "dsp"
os.environ["DISPLAY"] = ":0"                 #Headerless setup

class Controller:
    """ Class to interface with a Joystick """
    joystick = 0
    joystick_count = 0
    numaxes = 0
    numbuttons = 0

    def __init__(self):

        os.environ["DISPLAY"] = ":0"        # For headerless operation
        os.environ["SDL_AUDIODRIVER"] = "dsp"

        pygame.joystick.init()              # Initialize pygame

        # Wait for joystick to connect
        while pygame.joystick.get_count() == 0:
            print("waiting for joystick count = %i" % pygame.joystick.get_count())
            time.sleep(10)
            pygame.joystick.quit()
            pygame.joystick.init()

        # Initialize joystick
        self.joystick = pygame.joystick.Joystick(0)     # Assume joystick always first
        self.joystick.init()                            # Initialize joystick
        print(f"Initialized Joystick: {self.joystick.get_name()}")

        # Print information on connected joystick
        self.numaxes = self.joystick.get_numaxes()
        self.numbuttons = self.joystick.get_numbuttons()
        print("joystick count: " + str(self.joystick_count))
        print("number axes: " + str(self.numaxes))
        print("number buttons: " + str(self.numbuttons))
        # count of joysticks=1, axes=27, buttons=19 for DualShock 3

    # Update button values
    def update(self):
        button_state = [0] * self.numbuttons
        button_analog = [0] * self.numaxes

        # Read analog values
        for i in range(0, self.numaxes):
            button_analog[i] = self.joystick.get_axis(i)

        self.a_joystick_left_x = button_analog[0]   # Joystick L - x direction      - Turret elevation
        self.a_joystick_left_y = button_analog[1]   # Joystick L - y direction      - Turret rotation
        self.a_joystick_right_x = button_analog[3]  # Joystick R - x direction      - Track FWD direction
        self.a_joystick_right_y = button_analog[4]  # Joystick R - y direction      - Track L-R direction
        self.a_joystick_L2 = button_analog[2]       # Trigger L2                    - Acceleration Forward
        self.a_joystick_R2 = button_analog[5]       # Trigger R2                    - Acceleration Reverse


        # Read digital values
        for event in pygame.event.get():
            for i in range(0, self.numbuttons):
                button_state[i] = self.joystick.get_button(i)

        self.cross = button_state[0]
        self.circle = button_state[1]
        self.triangle = button_state[2]
        self.square = button_state[3]
        self.l1 = button_state[4]
        self.r1 = button_state[5]
        self.l2 = button_state[6]
        self.r2 = button_state[7]
        self.select = button_state[8]
        self.start = button_state[9]
        self.ps = button_state[10]
        self.l3 = button_state[11]
        self.r3 = button_state[12]
        self.up = button_state[13]
        self.down = button_state[14]
        self.left = button_state[15]
        self.right = button_state[16]

        # refresh
        pygame.event.get()  #what does this do
        # return button_analog, button_state
        return button_analog

    def getAxisValue( self, axis ):
        value = self.joystick.get_axis( axis )
        return value

    def getButtonPress( self, button ):
        value = self.joystick.get_button( button)
        return value

def remap(old_val, old_min, old_max, new_min, new_max):
    # new_min = 0
    # new_max = 1
    return (new_max - new_min) * (old_val - old_min) / (old_max - old_min) + new_min

def main():
    pygame.init() # This can be added to a pygame controller function
    AutomaticMode = False
    FireMode = False
    Track_X = 0
    Track_Y = 0
    Turret_X = 0
    Turret_Y = 0
    Fire_cmd = 0

    try:
        # Talk to joystick
        p = Controller()    # Create a PS3 object

        print("Press [ESC] or Press PS3 O button to quit")
        # Loop indefinitely
        while True:
            p.update()  # Read the ps3 values

            # Button test
            if p.up:  # If UP is pressed
                print("Button up")
            elif p.left:  # If LEFT is pressed
                print("Button left")
            elif p.right:  # If RIGHT is pressed
                print("Button right")
            elif p.down:  # If DOWN is pressed
                print("Button down")

            if p.select:  # If SELECT is pressed
                print("Button select")
            elif p.start:  # If START is pressed
                print("Button start")
            elif p.ps:  # If PS is pressed
                print("Button ps")

            if p.cross:  # If CROSS is pressed
                print("Button cross")
            elif p.circle:  # If CIRCLE is pressed
                print("Button circle")
            elif p.triangle:  # If TRIANGLE is pressed
                print("Button triangle")
            elif p.square:  # If SQUARE is pressed
                print("Button square")

            if p.l1:  # If L1 is pressed
                print("Button L1")
            elif p.l2:  # If L2 is pressed
                print("Button L2")
            elif p.l3:  # If L3 is pressed
                print("Button L3")

            if p.r1:  # If R1 is pressed
                print("Button R1")
            elif p.r2:  # If R2 is pressed
                print("Button R2")
            elif p.r3:  # If R3 is pressed
                print("Button R3")

            # Joystick test
            # Left joystick
            if abs(p.a_joystick_left_x) > 0.1 or abs(p.a_joystick_left_y) > 0.1:
                if abs(p.a_joystick_left_x) > 0.1:
                    # print(p.a_joystick_left_x)
                    Turret_X = -p.a_joystick_left_x
                else:  # send out 0
                    Turret_X = 0
                if abs(p.a_joystick_left_y) > 0.1:
                    # print(p.a_joystick_left_y)
                    Turret_Y = p.a_joystick_left_y
                else:  # send out 0
                    Turret_Y = 0

                print(f"Left joystick: ({Turret_X},{Turret_Y})")

            # Right joystick
            if abs(p.a_joystick_right_x) > 0.1 or abs(p.a_joystick_right_y) > 0.1:
                if abs(p.a_joystick_right_x) > 0.1:
                    # print(p.a_joystick_right_x)
                    Track_X = -p.a_joystick_right_x
                else:  # send out 0
                    Track_X = 0
                if abs(p.a_joystick_right_y) > 0.1:
                    # print(p.a_joystick_right_y)
                    Track_Y = p.a_joystick_right_y
                else:  # send out 0
                    Track_Y = 0

                print(f"Right joystick: ({Track_X},{Track_Y})")

            # --------- FUNCTIONS-----------
            # Auto mode
            if p.select and p.up:  # Enable auto mode
                AutomaticMode = True
                print("Auto mode - enabled")
            elif p.select and p.down:  # Disable auto mode
                AutomaticMode = False
                print("Auto mode - disabled")

            # Fire control
            if p.l1 and p.r1:  # Fire turret
                print("Fire mode - Fire")
                Fire_cmd = 1
            else:
                Fire_cmd = 0

            string_Fire = "<Fire," + str(Fire_cmd) + "," + str(0) + ">"

            # Track control
            if p.l2 and p.r2:
                print("Brake")
                Track_X = 0
                Track_Y = 0
            elif p.l2:
                #             print ("Reverse: ")
                #             print (remap(p.a_joystick_L2, -1, 1, 0, 1))
                #             print ("+ LR: ")
                #             print (p.a_joystick_right_x)
                Track_X = p.a_joystick_right_x
                Track_Y = remap(p.a_joystick_L2, -1, 1, 0, 1)
            elif p.r2:
                #             print ("Forward: ")
                #             print (remap(p.a_joystick_R2, -1, 1, 0, 1))
                #             print ("+ LR: ")
                #             print (p.a_joystick_right_x)
                Track_X = p.a_joystick_right_x
                Track_Y = -remap(p.a_joystick_R2, -1, 1, 0, 1)

            string_Track = "<Track," + str(Track_X * 100) + "," + str(Track_Y * 100) + ">"

            # Turret control
            if abs(p.a_joystick_left_x) > 0.1:
                # print(p.a_joystick_left_x)
                Turret_X = -p.a_joystick_left_x
            else:  # send out 0
                Turret_X = 0
            if abs(p.a_joystick_left_y) > 0.1:
                # print(p.a_joystick_left_y)
                Turret_Y = p.a_joystick_left_y
            else:  # send out 0
                Turret_Y = 0

            string_Turret = "<Turret," + str(Turret_X * 100) + "," + str(Turret_Y * 100) + ">"

            time.sleep(0.01) # Introduce a delay for loop rate

    except KeyboardInterrupt:
        # CTRL+C exit on keyboard interrupt
        print("Program terminated by user.")


    finally:
        print("End of the line")
        pygame.quit()
        sys.exit() # Add sys.exit() to ensure proper exit

if __name__ == "__main__":
    main()
```
**Test3_ThreadingController.py**
https://github.com/CS326-PiTank/pitank/blob/main/controller.py

**controller.py**
```python

#  gamepad.py
#  
#  Copyright 2018 Francois De Bue
#  
#  This program show how work with game pad and a thread
#  This was used to drive a robot with arduino

from threading import Thread 
from inputs import get_gamepad

class XPAD(Thread):				# def class typr thread
	def __init__(self):			
		Thread.__init__(self)		# thread init class (don't forget this)
		self.A = 0			# all vars of gamepad, set init val to 0
		self.B = 0
		self.X = 0
		self.Y = 0
		self.LBumper = 0	
		self.RBumper = 0
		self.LThumb = 0	
		self.RThumb = 0
		self.LTrigger = 0	
		self.RTrigger = 0	
		self.Back = 0
		self.Start = 0
		self.LStickX = 0
		self.LStickY = 0
		self.RStickX = 0
		self.RStickY = 0
		self.DPadX = 0
		self.DPadY = 0
		
	def run(self):		# run is a default Thread function
		while True:	# loop for ever
			for event in get_gamepad():	# check events of gamepads, if not event, all is stop
				if event.ev_type == "Key":	# category of binary respond values
					if event.code == "BTN_SOUTH":
						self.A = event.state
					elif event.code == "BTN_EAST":
						self.B = event.state
					elif event.code == "BTN_WEST":
						self.X = event.state
					elif event.code == "BTN_NORTH":
						self.Y = event.state
					elif event.code == "BTN_TL":
						self.LBumper = event.state
					elif event.code == "BTN_TR":
						self.RBumper = event.state
					elif event.code == "BTN_THUMBL":
						self.LThumb = event.state
					elif event.code == "BTN_THUMBR":
						self.RThumb = event.state
					elif event.code == "BTN_START":
						self.Back = event.state
					elif event.code == "BTN_SELECT":
						self.Start = event.state
				
				elif event.ev_type == "Absolute":	# category of analog values
									# some values are from -32000 to 32000, or -256 to 256
									# here all values are mapped from -512 to 512 by bitshifting
					if event.code[-1:] == "Z":
						event.state = event.state<<1	# reduce range from 256 to 512
					else:
						event.state = event.state>>6	# reduce range from 32000 to 512
					
					if event.state < 40 and event.state > -40:  # dead zone of my joypad, check this one for yours
						event.state = 0
					
					if event.code == "ABS_Z":
						self.LTrigger = event.state
					elif event.code == "ABS_RZ":
						self.RTrigger = event.state
					elif event.code == "ABS_X":
						self.LStickX = event.state
					elif event.code == "ABS_Y":
						self.LStickY = event.state
					elif event.code == "ABS_RX":
						self.RStickX = event.state
					elif event.code == "ABS_RY":
						self.RStickY = event.state
					elif event.code == "ABS_HAT0Y":
						self.DPadX = event.state
					elif event.code == "ABS_HAT0X":
						self.DPadY = event.state
						
			# sample to use 2 channels
			# insert your code here, if you want to compute different mode from your joypad
			
			if (self.LStickX+self.LStickY)>20:
				print( "LstickX: {}, LStickY: {}".format (self.LStickX,self.LStickY))
				
			if (self.RStickX+self.RStickY)>20:
				print( "RstickX: {}, RStickY: {}".format (self.RStickX,self.RStickY))
	

def main():
	''' with gamepad thread, count continue all the time '''

	gamePad = XPAD() # creation thread joypad
	
	count = 0		# count represent continuity of your code
	
	gamePad.start() 	# start of gamepad thread, to read input of game pad (multitasking forever)
	
	while True:
		count = count + 1 	# your code
		
		if gamePad.A != 0: 	# your interaction
			count = count - 100
			print ("Count value: {}").format(count)
			
		print count
	
	gamePad.joint() 		# wait the end of joypad thread
		
if __name__ == "__main__":
	main()
```