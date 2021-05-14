Adds a string of data as a new entry in a zip file

### Example

    _libzipnew()
    
    _libzipaddblob(m.blobdata, m.zfilepath)

### Parameters

pblobdata: character or binary variable that contains the file data

pzfilepath: path fo the entry in the zip file

### Return value

None

### Remarks

When the _libzip object is destroyed, the file is closed and all the resources are released, even if m.ozip.zipclose() is not called.