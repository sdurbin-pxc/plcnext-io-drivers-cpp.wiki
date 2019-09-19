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

### Error 
```
enum Error
{
	NoError         = 0x0000, // No error found.
	InactiveChannel = 0x0001, // Channel MeasuringRange is set to Inactive
	UnknownError    = 0x0002, // Error is unknown.
	OverRange       = 0x8001, // Measuring range exceeded(overrange)
	OpenCircuit     = 0x8002, // Open circuit
	Invalid         = 0x8004, // Measured value invalid / no valid measured value available
	SupplyVoltage   = 0x8020, // Faulty supply voltage
	DeviceFault     = 0x8040, // Device faulty
	UnderRange      = 0x8080  // Below measuring range(underrange)
};
```  
---
### MeasuringRange  
**Note**:  To stop error lights and diagnostics from occuring when a channel is not in use, set the channel to *INACTIVE*.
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
---
### Filter 
```
enum Filter 
{
	Hz_30  = 0,  // 30 Hz Filter
	kHz_12 = 1   // 12 kHz Filter
};
```  
---
### MeanValue 
```
enum MeanValue
{
	Sample16 = 0, // 16 samples averaged
	NoMean   = 1, // Instantaneous value returned
	Sample4  = 2, // 4 samples averaged
	Sample32 = 3  // 32 samples averaged
};
``` 