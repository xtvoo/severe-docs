# memory

## Functions

### read
Used to read the data from the specified memory address or from the specified offset in the userdata.
Available types: `readi8`, `readu8`, `readi16`, `readu16`, `readi32`, `readu32`, `readi64`, `readu64`, `readf32`, `readf64`

### write
Used to write the data to the specified memory address or to the specified offset in the userdata.

### readbits
Used to read a range of bitCount bits from the source, at specified offset bitOffset, into an unsigned integer.

### writebits
Used to write a range of bitCount bits from the unsigned integer value to the destination.

### readstring

### writestring

### readvector

### writevector

### readbuffer
Reads size bytes from the specified memory address or from the specified offset in the userdata, and returns a new buffer object containing those bytes.

### writebuffer
Writes the bytes from the specified buffer object to the specified memory address or to the specified offset in the userdata.

### rtti
Given an address or a userdata and an offset, returns the RTTI type name if available, or nil otherwise.

### changed
Watches the specified memory address or the specified offset in the userdata for changes.
