Opens a zip file for reading

	m.ozip = _libzipopenfile(m.zipfilename, [m.zippassword])

### Parameters

zipfilename: Name of the zip file on disk

zippasword: Password of the zip file (optional)

### Return value

Returns a _libzip object

### Remarks

When the _libzip object is destroyed, the zipfile is closed.
