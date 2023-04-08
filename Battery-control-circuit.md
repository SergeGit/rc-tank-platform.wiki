# Introduction
The power supply for the electronics consists of a range of batteries that can be connected (voltage range 7V - 40V). 
The following functionality is realized with the circuit:
* Main battery connection, with the following functions
  * Voltage divider measurement on main battery
  * Mechanical switch ON/OFF of main battery
* Backup battery connection
  * Automatic switchover on main battery loss

The supply circuit is measured and controlled by the Arduino and has the following functions:
1. Measure the battery voltage
   1. To determine which battery is connected from list of batteries 
   2. Determine the state of charge
   3. Calculate voltage output for PWM voltage output
2. Connect/ disconnect the battery
   1. Close/open battery circuit connection based on state of charge
   2. Enable / disable power saving mode tank

# Circuit
![image](https://user-images.githubusercontent.com/22202747/229794223-c2010877-ad36-4d6c-b173-5b1734857ddf.png)

    Components:
     resistor   R1 = 100 kΩ
     resistor   R2 = 22 kΩ
     resistor   R3 = 720 Ω
     resistor   R4 = 22 kΩ
     diode      D1 = 1N4004 (400V, 1A)
     LED        D2 = Green
     transistor M1 = IRF3530 p-channel MOSFET
     relay      S1 = Relay
     switch     S2 = Mechanical switch

# Functions
![image](https://user-images.githubusercontent.com/22202747/230711697-18de4b93-5b61-40e2-a4cb-a949b0057a38.png)

![image](https://user-images.githubusercontent.com/22202747/230711914-bb5be5a1-90cb-414c-a39a-a658ba7f409d.png)

![image](https://user-images.githubusercontent.com/22202747/230731117-744abcc1-a598-40e2-b1e7-a0f4003e6b9f.png)


# Arduino
## Pin assignment

    // pin assignments
    const int analogInput = A1;  // Battery measurement on A1
    const int relayOutput = A0;  // Battery relay output pin on A0
    //bool batteryAvailable = false;
    //float vbat = 0.0;     // Calculated battery voltage
    //float vin = 0.0;      // Arduino input voltage
    float R1 = 100000.0;  // resistance of R1 (100K - 99.2) -see text
    float R2 = 21800.0;   // resistance of R2 (22K - 21.90) - see text!
    float vPow = 5.30;    // Maximum value for the analog pin (this can be measured between GND and +5V on arduino)


## Initialization setup
**Relay control**

    // Relay Control
    void RelayCtrlSetup(int digitalpin)
    {
      pinMode(digitalpin, OUTPUT);
      digitalWrite(digitalpin, LOW);
    }

**Battery measurement (voltage divider)**

    // Battery Measurement
    void BatteryReadSetup(int analogpin)
    {
      pinMode(analogpin, INPUT);
    }


## Functions
**Relay control - Open / close relay**

    void RelayCtrl(bool cmd)
    {
      if(cmd){
        digitalWrite(relayOutput, HIGH);  // Close relay
      } else {  
        digitalWrite(relayOutput, LOW);   // Open relay  
      }
    } 

**Battery measurement - Open / close relay**

    bool BatteryRead(int analogpin){
      bool batteryResult;
      float vin = (analogRead(analogpin) * vPow) / 1024.0;  // analog pin input voltage
      //float vin = map(analogRead(analogpin), 0, 1023, 0, vPow);  //Does not work
      float vbat = vin / (R2 / (R1 + R2));                  // calculated battery voltage
  
      // battery not connected
      if (vin<0.09){
          vbat=0.0;   //statement to quash undesired reading
          Serial.println("No battery is connected");
          batteryResult = false;
        }
  
      // identify battery based on voltage and calculate the lower limit
      float vlimit = 2*3.3;   // identify battery and calculate lower limit & always higher than vpow
  
      if (vbat>vlimit){
        batteryResult = true;
      } 
      else if (vbat <= vlimit){
        batteryResult = false;
      }

      Serial.println(vbat);
      return batteryResult;
    }



    void loop()
    {
      bool relaycmd = BatteryRead(analogInput);
      RelayCtrl(relaycmd);
    } 

## Loop
    void loop()
    {
      bool relaycmd = BatteryRead(analogInput);
      RelayCtrl(relaycmd);
    } 