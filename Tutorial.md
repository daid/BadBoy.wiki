### WARNING Unfinished content ahead WARNING
### WARNING Unfinished content ahead WARNING
### WARNING Unfinished content ahead WARNING

# Required tools
* [BGB emulator](https://bgb.bircd.org/)
* [Python](https://www.python.org/) version 3.6 or higher
* BadBoy Emulator
* BadBoy Disassembler
* [rgbds](https://github.com/rednex/rgbds)
* Some kind of text editor ([Programmers notepad](https://www.pnotepad.org/), [Notepad++](https://notepad-plus-plus.org/), [Visual Studio Code](https://code.visualstudio.com/)
* gnu make

# Knowledge/skills required
* Good knowledge of the Gameboy hardware and CPU. https://gbdev.io/ has a lot of resources. Be sure to at least understand the basic hardware. Essential are:
  * Assembly code
  * Bank switching and memory bank controller (mbc)
  * How the video hardware rendering works, VRAM, background, window and OAM sprites should be familiar topics.
* Time. Lots of time.
* Understanding on how to run things from the command line.
* Time. Lots of time.

# Steps

1. Run the rom in BadBoy Emulator with instrumentation output enabled: `./BadBoy game.gbc -o game.output.1`
   Play the game for a bit, especially do things to access as many different things as possible, open menus, die, wait for a demo to play, etc. It is not a huge problem if you miss things here. No need to do a full playtrough, just cover the basic actions of the game. Store the resulting `game.output.1` file somewhere so you do not lose it.
2. Generate your first disassembly, run `python3 tools/main.py game.gbc --instrumentation game.output.1 --output game`. This will run the disassembler feeding it with data from the emulator. (TODO: What to do if this crashes due to `rst` based jump tables?)
   The result will be a directory named `game` with a whole bunch of files. A src file per bank, and a bunch of support files.
3. Open `game/src/bank00.asm`, you should start seeing assembly instructions with addresses. And possibly data sections. Really depends a lot on the ROM.  But scroll a bit down, and you should see a `Reset:`, which is the entry point of the ROM, where it begins executing at address $0100. Straight after you see a `jp` (or first a `nop` and then a `jp`). After the jp is a label, it's something senseless as `code_000_2161`, not that useful.
4. Search the `game/src/bank00.asm` for the label with a semicolon (in this case `code_000_2161:`) after this label, add a new label, so it looks like:
```
code_000_2161:
Init:
    ...
```
5. Save the file and run `make` in the `game` directory. This will rebuild the rom, the resulting rom will be exactly the same as your original ROM. But, during this step the "symbol file" is generated. Next to `game.gb` there will be `game.sym`.
6. We will re-run the disassembler with the symbol file: `python3 tools/main.py game.gbc --instrumentation game.output.1 --sym game/game.sym --source game --output game`.
   This will re-make the disassembly but now with the added knowledge from the `Init:` label we added.
7. If we re-open `game/src/bank00.asm` and goto the `jp` instruction at $0100 you will notice that the label there has been updated to be `Init` instead of `code_000_2161`. And while this label had only a single reference, sometimes there are hundreds of references to a label, so updating them all like this is safe and quick.
8. Another reason for having the `game.sym` file is in the BGB emulator. While the BadBoy emulator is good for getting an instrumentation file, BGB is perfect for debugging the ROM. You can inspect memory, the video memory, modify code on the fly, place breakpoints, etc... it is a really powerful tool. And, it reads the `.sym` file generated from re-building the ROM. Allowing you to better see what is going on.