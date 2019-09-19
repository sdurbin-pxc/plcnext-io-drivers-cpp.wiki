Represents an individual input channel on a AI2/AO2 module. This class is used to configure the channel's input type, read input value and channel specific diagnostics.

## Inherits: AXLInput

## No Public Constructor Needed  

These classes should only be constructed internally from the *AXC2152* class's initialization.  
 
## Public Functions  

### setInputRange(ushort *inputRange*)  
 
Sets the output type and range of the channel.  Note that voltage and current inputs require different physical wiring.  
 
**Parameters**:  
  * inputRange (ushort):  Input type/range to set. Defined by enumeration InputRange  
 
**Returns**:  bool  
  * true: succeeded  
  * false: failed  
 
A structure with three data members:  status, param1, param2. Details of the meaning of these data members can be found in the following DiagnosticsInfo structure description.  

---