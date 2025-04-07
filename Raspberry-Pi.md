# Introduction
For the Rpi the following steps will be done.

- [x] Install Raspbian
- [x] SSH into Pi3
- [ ] Remote connect via VS code
- [ ] Set up PS3 controller
- [ ] I2C communication to Arduino


# Installation 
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
$ ssh Pi3@192.168.5.x
```




# Raspberry Nano
Connect either via USB or via Wifi:

```bash
$ ssh piTank.local
$ ssh piTank@192.168.5.x
```





# Pinout
![image](https://user-images.githubusercontent.com/22202747/230927301-bf5023d0-ac04-4f27-b386-09dd116f432e.png)
