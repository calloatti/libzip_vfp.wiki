End the process of creating a zip file and actually creates the zip file on disk

_libzipclose(pzipfilename, [pzippassword], [pzipdatetime], [puseprogress]

### Example

    _libzipnew()
    
### Parameters

pzipfilename  
pzippassword  
pzipdatetime  
puseprogress  

### Return value

Returns an object with 2 properties: "result" and "resultstr". result will be 0 if the zip was created successfully. resultstr will contain a description of the numeric result code.

### Remarks

TODO