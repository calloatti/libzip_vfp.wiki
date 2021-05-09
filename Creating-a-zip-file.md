### To create a zip file:

	_libzipnew()

This creates a cursor named `_libzip_temp`

### To create a new entry from a file to the zip file:

	_libzipaddfile(sfilepath, zfilepath)

Where `sfilepath` is the path of the file on disk, and `zfilepath` is the path that the file will have on the zip file. For example:

	_libzipaddfile('C:\Windows\System32\ActivationManager.dll', 'System32\ActivationManager.dll')

To aid in converting a path on disk to a path on the zipfile, you can use _libziprebasepath, for example:

	zfilepath = _libziprebasepath('C:\Windows\System32\ActivationManager.dll', 'C:\Windows')

returns `'System32\ActivationManager.dll'`

### To create a new entry from a string of characters or binary data:

	_libzipaddblob(pblobdata, pzfilepath)

This will allocate memory, copy the data, and store the pointer in the _libzip_temp table. This memory will be released when closing the zip file.

### To create a new entry from a pointer to some data in memory:

	_libzipaddbuffer(pbuffer, pzfilepath)

The memory allocated will also be released when closing the zip file.

### To add a directory entry to the zip file:

	_libzipadddir('System32\somedirectory\anothersubdirectory\yetanotherdirectory')

This is only used to add empty directories to the zip file, there is no need to add directories that will be used to store files, this will be done automatically when closing the zip file.

### To close the zip file:

	_libzipclose(pzipfilename, pzippassword, pzipdatetime, puseprogress)

The zip file will be created and the entries compressed and added to the file when closing it. Adding entries just updates the temp table _libzip_temp, all the work is done when calling _libzipclose

* pzipfilename: name of the zip file to create on disk. If the file exists it will overwritten, not updated.

* pzippassword: optional. Use '' if you need to pass additional parameters

* pzipdatetime: optional, a datetime that will be used to set the creation/modification/access times of all the entries on the zip file, instead of using the original values. Use '' if you need to pass additional parameters.

* puseprogress: When .t., _libzipprogress.prg is called periodically while adding entries to the zip file. Only use for large zip files.

When in a development environment, the table _libzip_entries will remain open for debugging purposes.