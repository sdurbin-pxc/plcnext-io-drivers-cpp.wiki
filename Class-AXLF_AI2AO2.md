Represents an AI2/AO2 card that is connected to an AXC 2152 controller.  This class inherits the AXLModule's functionality, and instantiates two [AI2_Channel](https://github.com/sdurbin-pxc/plcnext-io-drivers-cpp/wiki/Class-AI2_Channel) and two [AO2_Channel](https://github.com/sdurbin-pxc/plcnext-io-drivers-cpp/wiki/Class-AO2_Channel) classes that represent the physical I/O.  

## Supports Part Numbers:  
2702072 - AXL F AI2 AO2 1H  
1035429 - AXL F AI2 AO2 XC 1H  

## Inherits: AXLModule  

## No Public Constructor Needed  

These classes should only be constructed internally from the *AXC2152* class's initialization.  
 
## No Public Functions  

All of the functionality for this module resides in the channel classes.  

## Public Members  

### ai2: struct AXL_AI2   

AXL_AI2 is a structure that contains two AI2_Channel pointers:  
Also, the channels are wrapped in a structure to maintain similar use-patterns between modules:  
```
struct
{
   AI2_Channel* channel[2]
}
``` 

### ao2: struct AXL_AO2

The AXL_AO2 is a structure that contains two AO2_Channel pointers.  
Also, the channels are wrapped in a structure to maintain similar use-patterns between modules:  
```
struct
{
   AO2_Channel* channel[2]
}
``` 

### Quick snippet example of what reading the value of the AI2 on the first module index (0):

```
AXLF_AI2AO2* ai2ao2 = dynamic_cast<AXLF_AI2AO2*>(axlModules[0]);

double value;
uint err = ai2ao2->ai2->channel[0]->getValue(value);
```  
***value*** now contains the input value of the ai2's first channel.  
***err*** now contains any errors on the channel or failure to read.