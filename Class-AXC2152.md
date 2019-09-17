The AXC2152 is the main class that connects to the PLCnext runtime’s shared memory to enable communication to I/O modules and receive system diagnostic information. The class scans the I/O modules, and initiates the appropriate subclasses needed to utilize them.  

## Constructor  
 
### AXC2152(void)  
 
The constructor initializes the memory mapping to attach to the I/O module driver and attempts to scan the available modules. If the mapping or scanning of the modules fail, the initialized property will be set to false, and the corresponding error will be reflected in initError.  To re-attempt initialization, the initialize function can be called.  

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
 
**Returns**:  DiagnosticsInfo  
 
A structure with three data members:  status, param1, param2. Details of the meaning of these data members can be found in the following DiagnosticsInfo structure description.  

---

### initialize(void)  
 
Attach the class to the shared memory of the driver.  Note:  This function is called in the constructor, you should only have to call this if the *isInitialized* function returns false;
 
**Parameters**: None 
 
**Returns**:  bool
 
**true**: Successful initialization of bus communication.
**false**: Initialization failed.  Error is retrieved by calling *getInitializationError()*  
 