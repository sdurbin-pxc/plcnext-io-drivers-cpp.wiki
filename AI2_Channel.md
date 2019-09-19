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
### setInputRange(ushort *inputRange*): bool  
 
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