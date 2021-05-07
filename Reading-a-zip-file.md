
	m.ozip = _libzipopenfile(m.zipfilename, [m.zippassword])

[_libzipopenfile](https://github.com/calloatti/libzip_vfp/wiki/libzipopenfile)


The returned object class is _libzip

The eindex[n], ename[n], epath[n] and entries properties are set as soon as the zip file is opened.

	for m.lnx = 1 to m.ozip.entries
		?m.ozip.eindex(m.lnx), m.ozip.ename(m.lnx), m.ozip.epath
	endfor

To retrieve the rest of the properties for an entry with index n, you need to call zipentrygetstats:

	m.ozip.zipentrygetstats(n)

If you want to retrieve the properties of all the entries in the zip file:

	m.ozip.zipentrygetstats()

This is done this way because retrieving the properties for all the entries takes time.

To extract one of the entries to disk (outpath is the target name of the file on disk):

	m.ozip.zipentrytofile(m.entryindex, m.outpath)

To extract one of the entries to a variable:

	m.filedata = m.ozip.zipentrytostring(m.entryindex)

To extract one of the entries to a memory buffer and obtain a pointer to that buffer:

	m.bufferptr = m.ozip.zipentrytobuffer(m.entryindex)

