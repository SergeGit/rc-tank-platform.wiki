# Links 
[Youtube - Get started with a D1 mini (ESP8266) in under 5 minutes](https://www.youtube.com/watch?v=WnRk8w7SyTo)

# Steps Arduino IDE
## Install **Arduino IDE**

## Install CH340 driver
The Wemos D1 uses the __CH340 chipset__. Installation of the driver is done on the Host computer. Drivers for this chipset can be found on [https://docs.wemos.cc](https://docs.wemos.cc/en/latest/ch340_driver.html).

## Add "ESP8266" to Arduino IDE board manager
Open the IDE and go to File > Preferences > "Additional Board Manager URLs"

And add the following Url:
```
https://arduino.esp8266.com/stable/package_esp8266com_index.json
```