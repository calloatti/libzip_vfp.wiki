# Reading a zip file

	m.ozip = _libzipopenfile(m.zipfilename, [m.zippassword])

### Parameters

zipfilename: Name of the zip file on disk

zippasword: Password of the zip file (optional)

### Return value

Returns a _libzip object

### Remarks

When the _libzip object is destroyed, the zipfile is closed.

To create a _libzip object without opening a file:

	m.ozip = _libzipopenfile()

This can be used when you have to process more than one file reusing the same _libzip object.

	m.ozip = _libzipopenfile()
	scan
		m.ozip.openfile(table1.field1)
		* do something
		m.ozip.close()
	endscan


