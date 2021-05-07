To create a _libzip object without opening a file:

	m.ozip = _libzipopenfile()

This can be used when you have to process more than one file reusing the same _libzip object.

	m.ozip = _libzipopenfile()

	scan

		m.ozip.zipopenfile(table1.field1)

		* do something

		m.ozip.zipclose()

	endscan


