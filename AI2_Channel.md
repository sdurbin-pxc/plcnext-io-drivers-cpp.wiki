Represents an individual input channel on a AI2/AO2 module. This class is used to configure the channel's input type, read input value and channel specific diagnostics.

## Inherits: AXLInput

## No Public Constructor Needed  

These classes should only be constructed internally from the *AXC2152* class's initialization.  
 
## Public Functions  

### setInputRange(ushort *inputRange*)  
 
Sets the input type (current or voltage),  and range of the channel.  Note that voltage and current inputs require different physical wiring.  
 
**Parameters**:  
  * inputRange (ushort):
    * Input type/range to set. Defined by enumeration *InputRange*  
 
**Returns**:  bool  
  * true: succeeded  
  * false: failed  
---
### setFilter(ushort *filter*)  
 
Sets the input filter on the channel. 
 
**Parameters**:  
  * filter (ushort):  
    * Filter frequency to set. Defined by enumeration *Filter*  
 
**Returns**:  bool  
  * true: succeeded  
  * false: failed  
---
### setMeanValue(ushort *meanValue*)  
 
Sets the number of samples that are averaged to determine the channel's input value.
 
**Parameters**:  
  * meanValue (ushort):
    * Number of samples to average. Defined by enumeration *MeanValue*    
 
**Returns**:  bool  
  * true: succeeded  
  * false: failed  
---