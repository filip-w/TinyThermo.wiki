# Welcome to the TeenyThermo wiki!  
<img src="https://drive.google.com/uc?export=view&id=1DGSzpSRXoh9bpPBaYvshYw4Cg8uiGRt0" width="50%">  

A low-cost and accurate open source thermocouple to CAN module for the DIY enthusiast.  
Modular design, with readily available modules. Based on Arduino Nano, MAX31855 and MCP2515 CAN-module.

# Hardware
## Connectors
### Mini thermocouple connector
Search ebay for "type k connector"  
<img src="https://drive.google.com/uc?export=view&id=1E-IZT2HgfCYqAt4lk-QBsdkgAUFBpKYn" width="30%">  
### M12 5-pin connector
Search ebay for "M-12 5-pin"  
<img src="https://drive.google.com/uc?export=view&id=1E-OJZjG0U2pHvYKkHTzf0BvyJQIADJyN" width="30%">  

## Modules
### CAN mcp2515 module
<img src="https://drive.google.com/uc?export=view&id=1DsmgYTPVMUl9YUCqnLVLg7HM4B8bQWpS" width="30%">  

Determine if you need to activate the CAN-termination with the jumper.
### Power supply module
Mini DC-DC 12-24V To 5V 3A Step Down Power  
Search ebay for "mini dc-dc 12-24"  
<img src="https://drive.google.com/uc?export=view&id=1DzaK9o4Li_P-uchNmHaelQV-eKkaQeCx" width="30%">
<img src="https://drive.google.com/uc?export=view&id=1DzWwgtbAcGp-8Tc079ZzRM1hybfj31LJ" width="25%">  
Prepare the module by performing the following steps
* Bridge the pads for 5v with solder.
* Adjust the voltage to 5 volt with the potentiometer.
* Solder on a 4-pin pin header.
### Microcontroller  
Arduino nano  
<img src="https://drive.google.com/uc?export=view&id=1DyGZpyj5Po2U3qiv4EBD-bu_rZPpj0XE" width="25%">
 
If fitted ,desolder the ISP header.
### Logic level shifter module
<img src="https://drive.google.com/uc?export=view&id=1DvQlki7nLWElGDdzXBkPgJgaXNT6RRNp" width="25%">

## Assembly
<img src="https://drive.google.com/uc?export=view&id=1Ddn7yH06eK4jtEf1pFX9np-QqG0VW8yp" width="40%">  
<img src="https://drive.google.com/uc?export=view&id=1Dj1mRlmUJIMuDl9SfdlUM2WSLFB-APkG" width="40%">  

## Schematic
<img src="https://drive.google.com/uc?export=view&id=1smZ2DH1N9tnf2adTnMeDyKaviL3eeLed">  

# Software
## CAN-message description
The module sends 1 8-byte CAN message.  
The CAN-message consist of 4 temperature signals.  
Each temperature signal is 16 bits long.  
A DBC-file is available in the projects code section.  
## Configuration
<img src="https://drive.google.com/uc?export=view&id=1E16g3b9vq0E5YxnmU8XJAd_fibtRks8m" width="40%">  

### CAN Buadrate and message ID
Base id is preset in software to **0x600** (hex).  
With switch number 1 and 2 the user are able to offset the actual CAN-message id from the base ID.  
The following switch settings results in the following CAN-message ID.
* 00 600
* 01 601
* 10 602
* 11 603

### Filter setting
Switch number 4, marked low pass filter will activate 1 sec moving average filter on all four thermocouple channels.  
Filter implementation is realized using the FIR filter by Leeman Geophysical LLC library.
### Update rate
Main loop update rate is preset to 10Hz.  
This means that the CAN-message update rate is updated 10 per second.  
All 4 thermocouple frontends channels is scanned 10 per second.  

The user has the ability to change this in the software under "General Setup".  
Change the variable **UpdateRate** to the desired update rate in hertz.
## Arduino project
## Error codes

