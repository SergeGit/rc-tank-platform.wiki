# Links 
https://github.com/CS326-PiTank/pitank/blob/main/controller.py
https://gist.github.com/effedebe/6cae2a5849923fb373ab749594b9ed50

# Set up 
Setting up PS3 Six-Axis controller
https://pythonhosted.org/triangula/sixaxis.html
https://pimylifeup.com/raspberry-pi-playstation-controllers/

# Bluetooth - PS3 SixAxis controller 
## Installation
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

## Pairing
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

# Code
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