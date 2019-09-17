A class that represents the base for the derived I/O module classes. This class will need to be cast into a specific I/O module class to realize its functionality.

## No Public Constructor Needed

These classes should only be constructed internally from the *AXC2152* class's initialization. 

## Public Functions  

### getType(void)
 
Get the module type.
 
**Parameters**: None  
 
**Returns**:  uint 
 
This uint value corresponds to the AXL_MODULE_* constants that are associated with each class.

---  
### getSlotNumber(void)
 
Get the slot number of the module. This corresponds to the physical order of the modules attached to the controller from left to right. The first index is zero.
 
**Parameters**: None  
 
**Returns**:  uint 
 
The slot number (zero based index).

---  

### getOrderNumber(void)
 
Get the module's order/part number.
 
**Parameters**: None  
 
**Returns**:  uint 
 
The part number of the device.

---  

### getSerialNumber(void)
 
Get the module's serial number.
 
**Parameters**: None  
 
**Returns**:  uint 
 
The serial number of the device.

---  

### name(void)
 
Get the module's serial number.
 
**Parameters**: None  
 
**Returns**:  string  
 
Returns a string representation of the module type, ie. ("AI8", or "DI8 DO8", etc)