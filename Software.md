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