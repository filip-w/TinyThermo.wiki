# Welcome to the TeenyThermo wiki!  
<img src="https://user-images.githubusercontent.com/19527360/197715762-296d8adb-4eb1-4c4a-ade1-bad1a5c5d724.jpg" width="50%">

A low-cost and accurate open source thermocouple to CAN module for the DIY enthusiast.  
Modular design, with readily available modules. Based on Arduino Nano, MAX31855 and MCP2515 CAN-module.

Application example:
* Automotive
* Motorsport
* Datalogging
* Engine protection
* Individual cylinder tuning
* Exhaust gas temperature (EGT)

Features:
* Cold-Junction compensation
* 4 channels

## Where can i by one?
Kits etc. will be available on my [my Tindie store](https://www.tindie.com/stores/filipwie/) 

# Hardware
## Connectors
### Mini thermocouple connector
Search ebay for "type k connector"  
<img src="https://user-images.githubusercontent.com/19527360/197717164-cdf4b07a-f4ce-4ed5-8347-b4557381769f.jpg" width="30%">  

### M12
5-pin connector  
Search ebay for "M-12 5-pin"  
<img src="https://user-images.githubusercontent.com/19527360/197717287-8bbf7c00-a172-45c3-acb6-b81e7d77e7ab.jpg" width="50%">  

## Modules
### CAN mcp2515 module
<img src="https://user-images.githubusercontent.com/19527360/197717389-b6a1e21d-3574-4669-8735-47b3d6854cda.jpg" width="30%">  

Determine if you need to activate the CAN-termination with the jumper named "CAN termination".  
Read about CAN-termination on [CAN bus topology](https://support.maxongroup.com/hc/en-us/articles/360009241840-CAN-bus-topology-and-bus-termination) for example.
### Power supply module
Mini DC-DC 12-24V To 5V 3A Step Down Power  
Search ebay for "mini dc-dc 12-24"  
<img src="https://user-images.githubusercontent.com/19527360/197717500-de007d60-f6d3-47e9-9333-6f687362964e.jpg" width="30%">
<img src="https://user-images.githubusercontent.com/19527360/197717674-7571f659-e236-4f29-b916-2ab1da46d1fc.jpg" width="25%">  

Prepare the module by performing the following steps
* Bridge the pads for 5v with solder.
* Adjust the voltage to 5 volt with the potentiometer.
* Solder on a 4-pin pin header.
### Microcontroller  
Arduino nano  
<img src="https://user-images.githubusercontent.com/19527360/197717798-0a6a7486-3602-4206-976e-c7cff32412b4.jpg" width="25%">
Prepare the module by performing the following steps
* If fitted ,desolder the ISP header.
### Logic level shifter module
<img src="https://user-images.githubusercontent.com/19527360/197717950-5912008c-f632-4f72-a91c-b4ef8abea9f4.jpg" width="25%">

## Assembly
<img src="https://user-images.githubusercontent.com/19527360/197718086-e9718cc5-6a52-4a32-9ca1-474c383beb7a.jpg" width="40%">  

<img src="https://user-images.githubusercontent.com/19527360/197718178-210c8c39-0188-4020-a9de-4175ce218888.jpg" width="40%">  

## Schematic
<img src="https://user-images.githubusercontent.com/19527360/197718283-7d19f710-e7d3-4a21-be3b-1544d42273c8.PNG">  

# Software
## CAN-message description
The module sends 1 8-byte CAN message.  
The CAN-message consist of 4 temperature signals.  
Each temperature signal is 16 bits long.  
A DBC-file is available in the projects code section.  
## Configuration
<img src="https://user-images.githubusercontent.com/19527360/197718419-11d7e8fe-9432-482e-a3a6-ee4bc148fd52.jpg" width="40%">  

### CAN Buadrate and message ID
Base id is preset in software to **0x600** (hex).  
With switch number 1 and 2 the user are able to offset the actual CAN-message id from the base ID.  
The following switch settings results in the following CAN-message ID.
* 00 600
* 01 601
* 10 602
* 11 603

### Filter setting
Switch number 4, marked low pass filter will activate a 1 sec moving average filter on all four thermocouple channels.  
Filter implementation is realized using the FIR filter by Leeman Geophysical LLC library.
### Update rate
Main loop update rate is preset to 10Hz.  
This means that the CAN-message is updated 10 times per second.  
All 4 thermocouple frontends channels is scanned 10 times per second.  

The user has the ability to change this in the software under "General Setup".  
Change the variable **UpdateRate** to the desired update rate in hertz.
## Arduino project
Required libraries:
* [autowp](https://github.com/autowp)/[arduino-mcp2515](https://github.com/autowp/arduino-mcp2515)
* [adafruit](https://github.com/adafruit)/[Adafruit-MAX31855-library](https://github.com/adafruit/Adafruit-MAX31855-library)
* [LeemanGeophysicalLLC](https://github.com/LeemanGeophysicalLLC)/[FIR_Filter_Arduino_Library](https://github.com/LeemanGeophysicalLLC/FIR_Filter_Arduino_Library)
## Error codes

