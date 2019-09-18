Represents a DI8/DO8 card that is connected to an AXC 2152 controller.  This class inherits the AXLModule's functionality, and instantiates an AXLF_DI8 and AXLF_DO8 class that represent the physical I/O.  

## Supports Part Numbers:  
2701916 - AXL F DI8/1 DO8/1 1H  
2702017 - AXL F DI8/1 DO8/1 XC 1H  
2702071 - AXL F DI8/3 DO8/3 2H  

## Inherits: AXLModule  

## No Public Constructor Needed  

This class should only be constructed internally from the *AXC2152* class's initialization.  
 
## No Public Functions  

All of the functionality for this module is realized via the AXLF_DI8 and AXLF_DO8 class members.  

## Public Members  

### di8: class AXLF_DI8   

Note that the AXLF_DI8 class that is for DI8 modules is reused here.

### do8: class AXLF_DO8

Note that the AXLF_DO8 class that is for DO8 modules is reused here.

### Quick snippet example of reading and writing to the digitals:

```
AXLF_DI8DO8* di8do8 = dynamic_cast<AXLF_DI8DO8*>(axlModules[0]);

// Read an individual channel:
bool state = di8do8->di8->channel[0].getValue();

// Read all channels:
char state = di8do8->di8->getValue();

// Write an individual channel:
di8do8->do8->channel[0].setValue(true);

// Write all channels:
di8do8->do8->setValue(0xAA);
```  