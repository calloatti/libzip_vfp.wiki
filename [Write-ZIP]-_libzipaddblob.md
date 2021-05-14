Adds a new entry to the zip file from a character/binary variable.

    _libzipaddblob(m.pblobdata, m.pzfilepath)

### Example

    _libzipnew()
    
    m.blobdata = 'This is the contents of the file'
    
    _libzipaddblob(m.blobdata, 'thisisatextfile.txt')

### Parameters

pblobdata: character or binary variable that contains the file data

pzfilepath: path of the entry in the zip file

### Return value

None

### Remarks

