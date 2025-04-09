# TODO
- [ ] i2c data transfer build
- [ ] rate of change
- [ ] parameters: iec-address, speed, etc
- [ ] threading for Raspberry Pi

Look into Data Transfer Objects ([[DTO | https://dev.to/izabelakowal/some-ideas-on-how-to-implement-dtos-in-python-be3]]) for sending over Measurement data and Commands over i2c link.

# Hardware
Communication between the Raspberry Pi and the Arduino is via I<sup>2</sup>C. This is a 2-wire communication link.  
The Arduino operates at 5V level and the Raspberry Pi operates at 3.3V level. To connect the I<sup>2</sup>C link between the controllers, a logic level converter which results in a bi-directional conversion from the 5V to 3.3V level. 

Connect the hardware using **logic level converter**:
1. Connect the GND pins of the Raspberry Pi and Arduino Nano.
2. Via logic level converter, connect the SDA pin of the Raspberry Pi to the A4 pin of the Arduino Nano.
3. Via logic level converter, connect the SCL pin of the Raspberry Pi to the A5 pin of the Arduino Nano.
4. Connect the 5V and 3.3V levels on the logic level converters.

![image](https://user-images.githubusercontent.com/22202747/230910742-f09cb0d6-3115-4fe0-90d4-656481bee74e.png)

# I<sup>2</sup>C communication settings
## Arduino
The Arduino operates as a slave on the I<sup>2</sup>C bus. 

To enable I<sup>2</sup>C on Arduino:
1. Set Arduino to slave with address `0x8` on I<sup>2</sup>C bus.
2. Run code.

## Raspberry Pi
Enable I<sup>2</sup>C on Raspberry Pi:
1. Open the terminal and run `sudo raspi-config`.
2. Select "Interfacing Options" and then "I<sup>2</sup>C".
3. Enable I<sup>2</sup>C and exit the configuration tool.

Install necessary Raspberry Pi packages. In the terminal using `apt-get` install the packages `python3-smbus` and `i2c-tools`
```bash
pi@piTank:~ $ sudo apt-get update
pi@piTank:~ $ sudo apt-get install python3-smbus
pi@piTank:~ $ sudo apt-get install i2c-tools
```
To verify connection between the Raspberry Pi I<sup>2</sup>C master and the Arduino slave, connect the Raspberry Pi and Arduino Nano and power on.
In the terminal run `i2cdetect` and detect the I<sup>2</sup>C slaves.
```bash
pi@piTank:~ $ sudo i2cdetect -y 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- 08 -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```
shows the I<sup>2</sup>C address of the Arduino Nano in the output.

# Code
The I<sup>2</sup>C communication works as with the I<sup>2</sup>C master either:
* **send data to slave**: data packet is sent to `slave `address `0x08` on I<sup>2</sup>C bus
* **request data**: data request is sent `slave` address `0x08` on I<sup>2</sup>C bus and the slave responds with data to be read

write_byte(addr, 0x1) # switch light ON

Run code on Raspberry pi
```python
pi@piTank:~/code/i2c $ python3 i2c_master_pi.py
```

## Arduino
**main.ino**
```c
/*
  Arduino Slave to Raspberry Pi Master
  test_python_ard.ino
  Connects to Raspberry Pi via I2c
*/

// Include the wire library for I2C
#include <Wire.h>

void setup()
{
  setup_i2c();
}

void loop()
{
  delay(100);
}
```

**i2c_comm.ino**
```c
/*
  Arduino Slave to Raspberry Pi Master
  i2c_comm.ino
  Upon i2c receive command read data from wire (format: <x,x><x,x><x,x>)
  Upon i2c request command sends data message to wire (format: <x,x><x,x><x,x>)
*/

String wire_out;
String message_out = "<10,20><15,40><8,7>"; // message out
String wire_in;                             // message in

void setup_i2c()
{
  // Serial initialisation (not necessary)
  Serial.begin(9600); // open the serial port at 9600 bps
  Serial.println("--- Running: i2c slave 1 --- ");

  // i2c intialization
  Wire.begin(0x8);              // Arduino Nano I2C address 0x8
  Wire.onReceive(receiveEvent); // function to be called when data is received
  Wire.onRequest(requestEvent); // function to be called when data is requested
}

void receiveEvent(int byteCount)
{
  // function read message
  receiveString();
}

void requestEvent()
{
  // function send message
  sendString(message_out);
}

void receiveInt()
{
  while (Wire.available())
  {

    int data = Wire.read(); // receive byte as integer
    // char data = Wire.read();  // receive byte as a character

    // process the received data below
    // digitalWrite(ledPin, data - 1);
  }
}

void receiveString()
{
  wire_in = "";
  while (Wire.available() > 0) // loop through all but the last
  {
    char c = Wire.read(); // receive byte as a character
    wire_in.concat(c);
  }
  Serial.println(wire_in);
}

void sendString(String wire_out)
{
  wire_out = "<10,20><15,40><8,7>"; // message to wire
  Wire.write(wire_out.c_str());     // send data (string) back to Raspberry Pi

  // write to serial
  Serial.println(F("---> request received"));
  Serial.print(F("sending message : "));
  Serial.println(wire_out);
}
```

## Raspberry Pi
**i2c_master_pi.py**
```python
#   RaspBerry Pi I2c Master for Arduino Slave
#   i2c_master_pi.py
#   Connects to Arduino via I2C

from smbus import SMBus

i2c_address = 0x8      # bus address slave
bus = SMBus(1)  # indicates /dev/i2c-1

#   Functions
def write_data(value):
    bus.write_byte(i2c_address, value)
    return -1

def read_data():
    data_received = bus.read_byte(i2c_address)
    #return data_received
    byte_list =[]
    try:
        data_received = bus.read_i2c_block_data(i2c_address, 0, 32)
        for i in range(len(data_received)):
            byte_list.append((data_received[i]))
        return byte_list
    except IOError as e:
        print(f"I/O error({e.errno}): {e.strerror}")
        return None

def send_message(message):
    try:
        encoded_message = [ord(char) for char in message]
        bus.write_i2c_block_data(i2c_address, 0, encoded_message)
    except IOError as e:
        print(f"I/O error({e.errno}): {e.strerror}")
        return None

def read_message():
    try:
        data_received = bus.read_i2c_block_data(i2c_address, 0, 32)
        return ''.join([chr(byte) for byte in data_received if (byte !=255)])
    except IOError as e:
        print(f"I/O error({e.errno}): {e.strerror}")
        return None

#   Loop
numb = 1

print ("Options 1: for LED ON | 0: for LED OFF | 3: request data message | 4: send data message")
while numb == 1:
    ledstate = input(">>>>   ")

    if ledstate == "1":
        write_data(1+1)
        # bus.write_byte(addr, 0x1) # switch light ON

    elif ledstate == "0":
        write_data(0+1)
        # bus.write_byte(addr, 0x0) # switch light OFF

    elif ledstate =="3":
        data = read_message()
        print(data)

    elif ledstate =="4":
        send_message("<10,20><15,40><8,7>")

    else:
        numb = 0
```

Simple variant:
```python

#   RaspBerry Pi I2c Master for Arduino Slave
#   i2c_master_pi.py
#   Connects to Arduino via I2C

from smbus import SMBus

i2c_address = 0x8      # bus address slave
bus = SMBus(1)  # indicates /dev/i2c-1

#   Functions
def write_data(value):
    bus.write_byte(i2c_address, value)
    return -1

def read_data():
    data = bus.read_byte(i2c_address)
    return data

#   Loop
numb = 1

print ("Enter 1 for ON or 0 for OFF or 3 to request for Arduino data")
while numb == 1:
    ledstate = input(">>>>   ")

    if ledstate == "1":
        write_data(1)
        # bus.write_byte(i2c_address, 0x1) # switch light ON

    elif ledstate == "0":
        write_data(0)
        # bus.write_byte(i2c_address, 0x0) # switch light OFF

    elif ledstate =="3":
        data = read_data()
        print(data)

    else:
        numb = 0
```