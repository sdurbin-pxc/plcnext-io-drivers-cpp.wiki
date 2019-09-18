Represents an AI2/AO2 card that is connected to an AXC 2152 controller.  This class inherits the AXLModule's functionality, and instantiates two AI2_Channel and two AO2_Channel classes that represent the physical I/O.  

#### Supports Part Numbers:  
2702072 - AXL F AI2 AO2 1H  
1035429 - AXL F AI2 AO2 XC 1H  

## Inherited from: AXLModule  

## No Public Constructor Needed  

These classes should only be constructed internally from the *AXC2152* class's initialization.  
 
## No Public Functions  

All of the functionality for this module resides in the channel classes.  

## Public Members  

### AXL_AI2 ai2    

Note that AXL_AI2 is a structure that contains two AI2_Channel pointers. (struct { AI2_Channel* channel[2])  

### AXL_AO2 ao2  

Note that AXL_AI2 is a structure that contains two AI2_Channel pointers. (struct { AI2_Channel* channel[2])  