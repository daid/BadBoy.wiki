Welcome to the BadBoy wiki!

![Alt text](https://g.gravizo.com/source/custom_mark10?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fdaid%2FBadBoy%2FHome.md)
<details> 
<summary></summary>
custom_mark10
  digraph G {
    ROM [shape=folder];
    Emulator;
    Instrumentation Data [shape=folder];
    Disassembler;
    Disassembly [shape=folder];
    Assembler;
    New ROM;

    ROM -> Emulator;
    Emulator -> Instrumentation Data;
    Instrumentation Data -> Disassembler;
    ROM -> Disassembler;
    Disassembler -> Disassembly;
    Disassembly -> Assembler;
    Assembler -> New ROM;
  }
custom_mark10
</details>