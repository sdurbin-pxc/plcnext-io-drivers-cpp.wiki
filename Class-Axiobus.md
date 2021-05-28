Axiobus is the main class that connects to the hardware, or PLCnext runtime’s shared memory to enable communication to I/O modules and receive system diagnostic information. The class scans the I/O modules, and initiates the appropriate subclasses needed to utilize them.  

## Constructors
 
### Axiobus(void)  
 
The default constructor initializes the library to interface with the I/O via the "PLCnext", and the process data is in "CYCLIC" mode.  This is the same as calling the subsequent constructor with the following parameters:  Axiobus(PLCNEXT, CYCLIC). See below for more information.

---

### Axiobus(Interface, BusMode)

**Parameters**: Interface, BusMode  

---  

## Public Functions  

### getModules(void)
 
Get the I/O modules that are physically attached to the AXC2152 and have successfully been scanned in the initialize function.  
 
**Parameters**: None  
 
**Returns**:  const vector<AXLModule*>  
 
A vector that contains the scanned AXLModule class objects. The order of the vector reflects the order that the associated physical I/O modules that are connected to the AXC2152.  The AXLModule classes that are returned in the vector need to be casted to the associated module class to gain functionality to the module.

---  

### getDiagnosticsInfo(void)  
 
Get diagnostics information about the AXC2152 system and associated I/O modules. 
 
**Parameters**: None 
 
**Returns**:  DiagnosticsInfo (struct)  
 
A structure with three data members:  status, param1, param2. Details of the meaning of these data members can be found in the following DiagnosticsInfo structure description.  

---

### initialize(void)  
 
Attach the class to the shared memory of the driver.  Note:  This function is called in the constructor, you should only have to call this if the *isInitialized* function returns false;
 
**Parameters**: None   
 
**Returns**:  bool  
 
**true**: Successful initialization of bus communication.  
**false**: Initialization failed.  Error is retrieved by calling *getInitializationError()*  

---

### getInitializationError(void)  
 
Get the error returned by the initialization function. This getter exists so you can catch an initialization error from the constructor.  
 
**Parameters**: None  
 
**Returns**:  uint  
 
**0**: No Error.  
**1**: Couldn't open the shared memory file.  
**2**: Couldn't create a memory map to the shared memory.  
**3**: Not initialized yet.  

---

### isInitialized(void)  
 
Returns if the class has been attached to the shared memory of the driver.
 
**Parameters**: None 
 
**Returns**:  bool
 
**true**: Class is initialized.  
**false**: Class is not initialized.  
 