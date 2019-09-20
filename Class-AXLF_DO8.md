Represents a DO8 card that is connected to an AXC 2152 controller.  This class inherits the AXLModule's functionality, and instantiates eight DO8_Channel classes that represent the physical I/O.  

## Supports Part Numbers:    
2688381 - AXL F DO8/2 2A 1H  
1035427 - AXL F DO8/2 2A XC 1H  

## Inherits: AXLModule  

## No Public Constructor Needed  

These classes should only be constructed internally from the *AXC2152* class's initialization.  
 
## No Public Functions  

All of the functionality for this module resides in the channel classes.  

## Public Members  

### channel: DO8_Channel*[8]  

An array of eight pointers to instantiated DO8_Channel classes.  

### Quick snippet example of utilizing the class/channels:  

```
AXLF_DO8* do8 = dynamic_cast<AXLF_DO8*>(axlModules[0]);

void setSingleChannel = do8->channel[0]->setValue(true);
void setAllChannels = do8->setValue(0xAA);  // sets channels to 10101010
```  