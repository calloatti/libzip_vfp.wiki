Adds a new entry to the zip file from a file on disk.

### Example

    _libzipnew()
    
    _libzipaddfile('c:windows\system32\aclui.dll', 'system32\aclui.dll')

### Parameters

pblobdata: character or binary variable that contains the file data

pzfilepath: path of the entry in the zip file

### Return value

None

### Remarks

