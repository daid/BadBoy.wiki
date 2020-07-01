Welcome to the BadBoy wiki!

## What is this?

BadBoy is a _Gameboy Emulator + Disassembler_. It provides a powerful set of tooling to assist in reverse engineering Gameboy games.

It consists of 2 major parts:
1. A gameboy emulator
2. The disassembler

## Process

![Alt text](https://g.gravizo.com/source/custom_mark10?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fdaid%2FBadBoy%2FHome.md)
<details> 
<summary></summary>
custom_mark10
  digraph G {
    ROM [shape=folder];
    Emulator;
    InstrumentationData [shape=folder];
    Disassembler;
    Disassembly [shape=folder];
    Assembler;
    NewROM [shape=folder];
    SymbolFile [shape=folder];

    ROM -> Emulator -> InstrumentationData -> Disassembler -> Disassembly -> Assembler -> NewROM;
    ROM -> Disassembler;
    Assembler -> SymbolFile -> Disassembler;
    Disassembly -> Disassembler [label="Annotations"];
  }
custom_mark10
</details>