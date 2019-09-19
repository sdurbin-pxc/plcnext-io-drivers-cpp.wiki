Represents an individual input channel on a AI2/AO2 module. This class is used to configure the channel's input type, read input value and channel specific diagnostics.

## Inherits: AXLInput

## No Public Constructor Needed  

These classes should only be constructed internally from the *AXC2152* class's initialization.  
 
## Public Functions  

### getValue(double& ret): uint    
 
Gets the current value of the input channel.  Note that you pass in the double *ret* by reference.  If there is an error on the channel, *ret* is not assigned a value. The return value will have the channel's error state.
 
**Parameters**:  
  * ret (double&):  
    * Reference to a variable of type double that will have the channel's input value assigned to if the function returns *Error::NoError*.    
 
**Returns**: uint  
  * This uint corresponds to the class' *Error* enumeration.  
---
### setMeasuringRange(ushort *measuringRange*): bool  
 
Sets the input type (current or voltage),  and range of the channel.  Note that voltage and current inputs require different physical wiring.  
 
**Parameters**:  
  * inputRange (ushort):
    * Input type/range to set. Defined by enumeration *InputRange*  
 
**Returns**:  bool  
  * true: succeeded  
  * false: failed  
---
### setFilter(ushort *filter*): bool  
 
Sets the input filter on the channel. 
 
**Parameters**:  
  * filter (ushort):  
    * Filter frequency to set. Defined by enumeration *Filter*  
 
**Returns**:  bool  
  * true: succeeded  
  * false: failed  
---
### setMeanValue(ushort *meanValue*): bool  
 
Sets the number of samples that are averaged to determine the channel's input value.
 
**Parameters**:  
  * meanValue (ushort):
    * Number of samples to average. Defined by enumeration *MeanValue*    
 
**Returns**:  bool  
  * true: succeeded  
  * false: failed  
---
## Enumerations  

### MeasuringRange  

```
enum MeasuringRange
{
	V_0_P10    = 0,  // 0 to +10 Volts
	V_N10_P10  = 1,  // -10 to +10 Volts
	V_0_P5     = 2,  // 0 to +5 Volts
	V_N5_P5    = 3,  // -5 to +5 Volts
	mA_0_P20   = 4,  // 0 to +24 milliamps
	mA_N20_P20 = 5,  // -20 to +20 milliamps
	mA_P4_P20  = 6,  // +4 to +20 milliamps
	INACTIVE   = 15  // Deactivate channel
};
```  
**Note**:  To stop error lights and diagnostics from occuring when a channel is not in use, set the channel to *INACTIVE*.
---