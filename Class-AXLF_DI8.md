Represents a DI8 card that is connected to an AXC 2152 controller.  This class inherits the AXLModule's functionality, and instantiates eight (DI8_Channel)[https://github.com/sdurbin-pxc/plcnext-io-drivers-cpp/wiki/Class-AXLF_DI8] classes that represent the physical I/O.  

## Supports Part Numbers:    
2700684 - AXL F DI8/2 110/220DC 1F  
2702783 - AXL F DI8/2 24DC 1F  
2702654 - AXL F DI8/2 48/60DC 1F  

## Inherits: AXLModule  

## No Public Constructor Needed  

These classes should only be constructed internally from the *AXC2152* class's initialization.  
 
## No Public Functions  

All of the functionality for this module resides in the channel classes.  

## Public Members  

### channel: [DI8_Channel](https://github.com/sdurbin-pxc/plcnext-io-drivers-cpp/wiki/Class-AXLF_DI8)*[8]  

An array of eight pointers to instantiated DI8_Channel classes.  

### Quick snippet example of utilizing the class/channels:  

```
AXLF_DI8* di8 = dynamic_cast<AXLF_DI8*>(axlModules[0]);

bool readSingleChannel = di8->channel[0]->getValue();
char readAllChannels = di8->getValue();
```  