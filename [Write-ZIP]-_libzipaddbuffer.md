Adds a new entry to the zip file from a memory pointer

    _libzipaddbuffer(m.buffer, m.zfilepath)

### Example

    m.ozip = _libzipopenfile(m.zipfilename)

    m.buffer = m.ozip.zipentrytobuffer(1)

    m.ozip.close()

    _libzipnew()
    
    _libzipaddbuffer(m.buffer, m.zfilepath)

### Parameters

pbuffer: a pointer to a memory buffer that contains data

pzfilepath: path of the entry in the zip file

### Return value

None

### Remarks

When `_libzipclose()` is called, the memory pointer buffer is released. `_ziplibfreebuffer(pbuffer)` may be used instead if not calling _libzipclose().

buffer will usually be obtained by calling the `zipentrytobuffer` method of a libzip object