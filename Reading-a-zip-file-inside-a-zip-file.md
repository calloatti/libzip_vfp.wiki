You can open zip files located inside a zip file this way:

    m.ozip1 = _libzipopenfile(m.zipfilename, [m.zippassword])

    m.buffer = m.ozip1.zipentrytobuffer(m.entryindex)

    m.ozip1.zipclose()

    *!* m.buffer is a pointer to an allocated memory block

    m.ozip2 = _libzipopenbuffer(m.buffer)

    *!* do things with m.ozip2

    m.ozip2.zipclose()

    *!* When using m.buffer with _libzipopenbuffer, the buffer is released when calling 
    *!* zipclose or the libzip objects gets destroyed.

The pointer returned by zipentrytobuffer can also be released by:

    _libzipfreebuffer(m.buffer)

Do not release it while its being used by a libzip object created with _libzipopenbuffer