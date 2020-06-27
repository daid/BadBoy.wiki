Welcome to the BadBoy wiki!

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