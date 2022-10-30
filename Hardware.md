## Connectors
### Mini thermocouple connector
Search ebay for "type k connector"  
<img src="https://user-images.githubusercontent.com/19527360/197717164-cdf4b07a-f4ce-4ed5-8347-b4557381769f.jpg" width="30%">  

### M12
5-pin connector  
Search ebay for "M-12 5-pin"  
<img src="https://user-images.githubusercontent.com/19527360/197717287-8bbf7c00-a172-45c3-acb6-b81e7d77e7ab.jpg" width="50%">  

Pinout:  
<img src="https://user-images.githubusercontent.com/19527360/198846428-0bb0093d-c74c-49ff-ac44-da0e98f55031.jpg" width="10%">  
1. Shield
2. 12-24VDC +
3. Ground -
4. CAN High
5. CAN LOW
## Modules
### CAN mcp2515 module  
Module for communication via CAN bus. The module supports CAN v2.0B with a speed of 1Mb/s. Powered with 5V and communicates with microcontroller via SPI.  
<img src="https://user-images.githubusercontent.com/19527360/197717389-b6a1e21d-3574-4669-8735-47b3d6854cda.jpg" width="30%">  

Determine if you need to activate the CAN-termination with the jumper named "CAN termination".  
Read about CAN-termination on [CAN bus topology](https://support.maxongroup.com/hc/en-us/articles/360009241840-CAN-bus-topology-and-bus-termination).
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
Bi-Directional Logic Level Shifter Converter Module 5V to 3.3V  
<img src="https://user-images.githubusercontent.com/19527360/197717950-5912008c-f632-4f72-a91c-b4ef8abea9f4.jpg" width="25%">

## Assembly
<img src="https://user-images.githubusercontent.com/19527360/197718086-e9718cc5-6a52-4a32-9ca1-474c383beb7a.jpg" width="40%">  

<img src="https://user-images.githubusercontent.com/19527360/197718178-210c8c39-0188-4020-a9de-4175ce218888.jpg" width="40%">  

## BOM
You can find a BOM-list in the projects code section, under the hardware folder.

## Schematic
<img src="https://user-images.githubusercontent.com/19527360/197718283-7d19f710-e7d3-4a21-be3b-1544d42273c8.PNG">  