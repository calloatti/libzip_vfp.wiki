Note: all entry names in the zip file use `/` instead of `\`. All FoxPro functions dealing with paths accept `/` in paths of filenames.

	m.ozip = _libzipopenfile(m.zipfilename, [m.zippassword])

The returned object class is _libzip

The eindex[n], ename[n], epath[n], eisdirectory[n] and entries properties are set as soon as the zip file is opened.

	for m.lnx = 1 to m.ozip.entries
		?m.ozip.eindex(m.lnx), m.ozip.ename(m.lnx), m.ozip.epath(m.lnx), m.ozip.eisdirectory(m.lnx)
	endfor

To retrieve the rest of the properties for an entry with index n, you need to call zipentrygetstats:

	m.ozip.zipentrygetstats(n)

If you want to retrieve the properties of all the entries in the zip file:

	m.ozip.zipentrygetstats()

This is done this way because retrieving the properties for all the entries takes time.

The list of properties for an entry and their default values are:

	evalidfields		= 0		which fields have valid values
	ename			= ''		name of the file/directory
	eindex			= 0		index within archive
	esize			= 0		size of file (uncompressed)
	ecompressedsize		= 0		size of file (compressed)
	edatetime		= {//::}	modification datetime
	ecrc			= 0		crc of file data
	ecompressionmethod	= 0		compression method used
	eencryptionmethod	= 0		encryption method used
	eflags			= 0		reserved for future use
	eisdirectory		= 0		1: entry is a directory
	epath			= ''		when opening a zip file, justfname(zipfilename) + '/' + ename

To extract one of the entries to disk (outpath is the target name of the file on disk):

	m.ozip.zipentrytofile(m.entryindex, m.outpath)

To extract one of the entries to a variable:

	m.filedata = m.ozip.zipentrytostring(m.entryindex)

To extract one of the entries to a memory buffer and obtain a pointer to that buffer:

	m.bufferptr = m.ozip.zipentrytobuffer(m.entryindex)

zipentrytofile, zipentrytostring and zipentrytobuffer can also use the entry name instead of an entry index as a parameter. 

In that case zipnamelocate(.t., .f.) is used internally to get the entry index.

	nindex = m.ozip.zipnamelocate(entryname, ignorecase, ignoredir)

ignorecase: t/f Ignore case distinctions.

ignoredir: t/f Ignores directory part of the entry name.

To close the zip file:

	m.ozip.zipclose()

You can reuse the ozip object to open another zip file, it will close the previously opened zip file if one is open.