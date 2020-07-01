This page outlines the extra markings the BadBoy disassembler adds to the disassembly.

`;; xx:xxxx` Indicates the start address of this line. Depending on the type of data before it can contain different results after this.

# Byte data
A common sight is:
`db $01, $02, $03, $04       ;; 04:2010 .?AT`

This is how byte data is exported, byte data is the most common on a new disassembly, so this is short and compact. After the address information there is 1 character per byte to indicate how this byte was used (according to instrumentation data from the emulator)
* **?**: Unknown
* **.**: Used as data, nothing else known
* **G**: Used as graphics
* **V**: Used in VRAM, but not as graphics (background tile or attribute data)
* **X**, **Y**: Used as OAM sprite X or Y position
* **T**: Used as OAM sprite tile number
* **A**: Used as OAM sprite attributes
* **S**: Used as value for a sound register ($FF10 to $FF30)
* **W**: Used as value the wave table ($FF30 to $FF40)
* **R**: Used as value for a register ($FF00 to $FF80 or $FFFF, if not a sound register)
