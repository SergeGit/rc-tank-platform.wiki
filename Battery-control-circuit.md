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

	// Configure Arduino pins
	const int batteryMeasInput = A1;  	// Battery measurement on A1
	const int relayOutput = A0;  		// Battery relay output pin on A0

	// Parameters
	float R1 = 100000.0;    // resistance of R1 (100K - 99.2) -see text
	float R2 = 21800.0;     // resistance of R2 (22K - 21.90) - see text!
	float v_ref = 5.30;    	// Maximum value for the analog pin (this can be measured between GND and +5V on arduino)
	float vmin;				// Battery information
	float vset;     		// Battery information
	float vmax;				// Battery information
	float v_tracks = 5.0;   // Track motor max voltage
	float v_turrets = 5.0;  // Turret motor max voltage

## Initialization setup

	void setup_Battery_supply(){
	  // pinout battery control
	  pinMode(relayOutput, OUTPUT);
	  pinMode(batteryMeasInput, INPUT);
	  
	  // Turn off relay - Initial state
	  RelayCtrl(false);
	  
	  // Print begin message
	  Serial.println("--------------------");
	  Serial.println("DC VOLTMETER");
	  Serial.print("Maximum Voltage: ");
	  Serial.print((int)(v_ref / (R2 / (R1 + R2))));
	  Serial.println("V");
	  Serial.println("--------------------");
	  Serial.println("");
	  
	  BatteryType(BatteryRead()); 	// first setup battery 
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

**Battery measurement - Measure battery voltage**

	// Voltage measurement on battery
	float BatteryRead(){
		float vin = (analogRead(batteryMeasInput) * v_ref) / 1024.0;   	// analog pin input voltage
		float vbattery = vin / (R2 / (R1 + R2));                    	// calculated battery voltage
		
		// battery disconnected
		if (vin<0.09){
			vbattery = 0.0;   //statement to quash undesired reading
			BatteryType(vbattery);
		}
		Serial.print("Vbat: ");
		Serial.print(vbattery);
		Serial.println("V");	
		return vbattery;
	}

**Battery check - Relay control base on battery voltage / Threshold to motors**

	// Battery check to control relay
	void BatteryCheck(){
	  bool relaycmd;
	  float vbat = BatteryRead();
	  
	  // relay control
	  if (vbat > vmin){
		  relaycmd = true;
	  }
	  else if(vbat <= vmin){
		  relaycmd = false;
	  }	  
	  
	  RelayCtrl(relaycmd);
	  
	  // refactor thresholds to battery voltage
	  if (abs(vset - vbat) > 0.5) {
		  vset = vbat; 
		  if (relaycmd) {
			  turret_SpeedThreshold = round(v_turrets/(vbat)*255);
			  track_SpeedThreshold = round(v_tracks/(vbat)*255);
			  
			  // battery voltage lower than minimum
			  if (turret_SpeedThreshold > 255){
				turret_SpeedThreshold =255;
			  }
			  if (track_SpeedThreshold > 255){
				track_SpeedThreshold =255;
			  }
			  
		  }
		  else {
			  turret_SpeedThreshold = 0;
			  track_SpeedThreshold = 0;
		  }
		  
		Serial.print("TrackThreshold: ");
		Serial.print(track_SpeedThreshold);
		Serial.print("TurretThreshold: ");
		Serial.print(turret_SpeedThreshold);
	  }
	}

**Battery type - Identification of battery connected**

	// Battery type 
	void BatteryType(float battery_voltage){
		int battery_type = 0;
		
		if(battery_voltage < 0.50){
			battery_type = 0;
		}
		if(battery_voltage > 5.00){
			battery_type = 1;
		}
		if(battery_voltage > 9.00){
			battery_type = 2;
		}		
		if(battery_voltage > 15.00){
			battery_type = 3;
		}			
		
		switch(battery_type){
			case 0:
			vmin = 0.0;
			vset = 0.0;
			vmax = 0.0;
			Serial.println("Value 0 received");
			Serial.println("No battery is connected");
			break;
			
			case 1:
			vmin = 4.6;	// vmin = 5.4V (0.9 V per cell)
			vset = 7.2; 	
			vmax = 8.2;		// vmax = 8.2V
			Serial.println("Value 1 received");
			Serial.println("NIMH 7.2V is connected");
			break;
			
			case 2:
			vmin = 6.8;	// vmin = 9.6V, 3.2V per cell
			vset = 11.1;	
			vmax = 12.6; 	// vmax = 12.6, 4.2V per cell
			Serial.println("Value 2 received");
			Serial.println("LiPo 3S 11.1V is connected");
			break;
			
			case 3:
			vmin = 15.4;	// vmin = 19.2V, 3.2V per cell
			vset = 22.2;	
			vmax = 25.2;	// vmax = 25.2, 4.2V per cell
			Serial.println("Value 3 received");
			Serial.println("LiPo 6S 22.2V is connected");
			break;
			
			default:
			vmin = 0.0;
			vset = 0.0;	
			vmax = 0.0;	
			Serial.println("Value outside 0,1,2,3 received");
			break;
		}			
	}

## Loop
    void loop()
    {
      BatteryCheck();     //Check battery
    } 