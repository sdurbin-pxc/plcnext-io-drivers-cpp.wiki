Represents an individual output channel on a AI2/AO2 module. This class is used to configure the channel's output type, set output value, and read channel specific diagnostics.

## Inherits: AXLOutput

## No Public Constructor Needed  

These classes should only be constructed internally from the *AXC2152* class's initialization.  
 
## Public Functions  

### getValue(double& ret): uint    
 
Gets the current setpoint of the output channel.  Note that you pass in the double *ret* by reference.  If there is an error on the channel, *ret* is not assigned a value. The return value will have the channel's error state.
 
**Parameters**:  
  * ret (double&):  
    * Reference to a variable of type double that will have the channel's output value assigned to if the function returns *Error::NoError*.    
 
**Returns**: uint  
  * This uint corresponds to the class' *Error* enumeration.  
---
### setOutputRange(ushort *outputRange*): bool  
 
Sets the output type (current or voltage),  and range of the channel.  Note that voltage and current outputs require different physical wiring.  
 
**Parameters**:  
  * outputRange (ushort):
    * Output type/range to set. Defined by enumeration *outputRange*  
 
**Returns**:  bool  
  * true: succeeded  
  * false: failed  
---
## Enumerations  

### Error 
```
enum Error
{
	NoError         = 0x0000, // No error found.
	InactiveChannel = 0x0001, // Channel OutputRange is set to Inactive
	UnknownError    = 0x0002, // Error is unknown.
	OverRange       = 0x8001, // Output range exceeded(overrange)
	OpenCircuit     = 0x8002, // Open circuit
	Invalid         = 0x8004, // Output value invalid
	SupplyVoltage   = 0x8020, // Faulty supply voltage
	DeviceFault     = 0x8040, // Device faulty
	UnderRange      = 0x8080  // Below output range(underrange)
};
```  
---
### OutputRange  
**Note**:  To stop error lights and diagnostics from occuring when a channel is not in use, set the channel to *INACTIVE*.
```
enum OutputRange
{
	V_0_P10    = 0,  // 0 to +10 Volts
	V_N10_P10  = 1,  // -10 to +10 Volts
	V_0_P5     = 2,  // 0 to +5 Volts
	V_N5_P5    = 3,  // -5 to +5 Volts
	mA_0_P20   = 4,  // 0 to +24 milliamps
	mA_P4_P20  = 6,  // +4 to +20 milliamps
	INACTIVE   = 15  // Deactivate channel
};
```  