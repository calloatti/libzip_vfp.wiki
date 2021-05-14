End the process of creating a zip file and actually creates the zip file on disk

    _libzipclose(pzipfilename, [pzippassword], [pzipdatetime], [puseprogress]

### Example

    m.ores = _libzipclose(m.zipname, m.zippassword, m.zipdatetime, m.useprogress)

    ?'_LIBZIPCLOSE RETURN VALUE: ', m.ores.result
    ?'_LIBZIPCLOSE RETURN STRING:', m.ores.resultstr
    
### Parameters

pzipfilename: Name of the zip file on disk

pzippassword: Password of the zip file (optional)
  
pzipdatetime: a datetime value that overrides the original last modified, created and last accessed datetimes, setting all entries datetimes to this value.

puseprogress: Pass .T. to call `_libzipprogress` periodically while the zip file is being created.

### Return value

Returns an object with 2 properties: "result" and "resultstr". result will be 0 if the zip was created successfully. resultstr will contain a description of the numeric result code.

### Code

https://github.com/calloatti/libzip_vfp/blob/main/source/_libzipclose.prg

### Remarks

If you want to pass puseprogress = .T. without setting a zip password or a datetime override, then use `''` for pzippassword and pzipdatetime.