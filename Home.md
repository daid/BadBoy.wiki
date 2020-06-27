Welcome to the BadBoy wiki!

![Alt text](https://g.gravizo.com/source/custom_mark10?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fdaid%2FBadBoy%2FHome.md)
<details> 
<summary></summary>
custom_mark10
  digraph G {
    size ="4,4";
    ROM [shape=box];
    ROM -> Emulator [weight=8];
    Emulator -> execute;
    main -> init [style=dotted];
    main -> cleanup;
    execute -> { make_string; printf};
    init -> make_string;
    edge [color=red];
    main -> printf [style=bold,label="100 times"];
    make_string [label="make a string"];
    node [shape=box,style=filled,color=".7 .3 1.0"];
    execute -> compare;
  }
custom_mark10
</details>