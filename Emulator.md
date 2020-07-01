The BadBoy Gameboy Emulator runs a normal gameboy emulator as you would expect. It is limited in functionality in respect of features/options for normal use.

## Running

You need to run BadBoy from the command line, it accepts a few commandline options:
```
./BadBoy rom_file.gb filename.gb [-o instrumentation.data] [-r replay_file] [-p]
```
* You need to supply the rom file.
* The instrumentation data is optionally an output and will be overwritten.
* The reply file will be recording all your input, unless `-p` is given at which point the replay is played back.

## Keybindings

BadBoy has hardcoded keybinding:
* Arrow keys: DPAD
* A key: B
* S key: A
* Return: Start
* Right shift: Select
* Tab: Fast forward
* Backspace: Super fast forward

## Instrumentation file

After quitting the emulator, and if `-o` was specified on the commandline, the emulator will write an instrumentation data file. This file contains records on how data was used in the emulator. Records are 128bit long, consisting of 2 64bit integers:
```
struct Record {
  uint64_t id;
  uint64_t used_as;
};
```
The `id` indicates for which piece of data this record is for. The `id` consists out of 2 parts, an "address" and a "TYPEID". The `used_as` has an "address" and "TYPEID" as well, next to "marks" to indicate how it was used.

For example, `id` could contain ID_ROM with address 0x0100, which indicates the first instruction that is ran after starting the rom. `used_as` will most likely only contain a `MARK_INSTR` to indicate that this address was executed as an instruction.

But other data could look differently. For example, graphics. If graphics are in bank 0x04 at address 0x7000, then the `id` field will be `ID_ROM` with address 0x13000 (0x7000 - 0x4000 + 0x04 * 0x4000). And `used_as` will indicate `MARK_DATA`, as it is used as data. But it will also indicate `ID_VRAM` to show it was copied to the VRAM area. And the address will be somewhere in the 0x0000 to 0x1800 range, which is used for storing graphics in VRAM.

Other common things, `MARK_INSTR|MARK_DATA`, indicating that this was part of an instruction, but not the first instruction byte, but data after it.

Bigger example:
```
ld a, $10       ; MARK_INSTR
                ; MARK_INSTR|MARK_DATA ID_ROM[0x2100]
ld hl, $2100    ; MARK_INSTR
                ; MARK_INSTR|MARK_DATA|MARK_PTR_LOW
                ; MARK_INSTR|MARK_DATA|MARK_PTR_HIGH
ld [hl], a      ; MARK_INSTR
```

The first `ld` byte is marked as `MARK_INSTR`, but the 2nd byte will be `MARK_INSTR|MARK_DATA`, with `ID_ROM` and address `0x2100` as `used_as`, indicating that the byte after the `ld` is used as a bank switch.

The data loaded to `hl` is marked as pointer as that is deferenced as a pointer on the 3rd instruction.

Defines:
```
    ID_MASK = (0xFF << 32)
    ID_ROM = (0x00 << 32)
    ID_VRAM = (0x01 << 32)
    ID_SRAM = (0x02 << 32)
    ID_WRAM = (0x03 << 32)
    ID_OAM = (0x04 << 32)
    ID_IO = (0x05 << 32)
    ID_HRAM = (0x06 << 32)
    MARK_MASK = (0xFF << 40)
    MARK_INSTR = (0x01 << 40)
    MARK_DATA = (0x02 << 40)
    MARK_PTR_LOW = (0x04 << 40)
    MARK_PTR_HIGH = (0x08 << 40)
    MARK_BANK_SHIFT = (48)
    MARK_BANK_MASK = (0xFFF << 48)
```

## Technical details

Data tracking works in the emulator very simple. As soon as data is copied from/to a register, the origin is tracked, if there is no origin, the current source is marked as origin for the data. When writing data somewhere the origin is updated to indicate where this was used.
Origins are "cleared" on any mathematical operation, as doing math on something before using it makes it uncertain of what the actual origin was, and data might suddenly have multiple origins.