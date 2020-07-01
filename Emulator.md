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
