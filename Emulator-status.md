This page outlines the state&quality of the C++ emulator BadBoy.

* Normal gameboy and Gameboy color are supported.
* Instruction emulation passes cpu_instr and instr_timing test from: https://gbdev.gg8.se/files/roms/blargg-gb-tests/ indicating high level of instruction accuracy.
* Video processor has decent compatibility on both DMG and CGB levels, but a few details are missing:
  * not all STAT interrupts implemented
  * video clock keeps running even if video is disabled, including LY register updates
* timer implementation not very accurate, timer speed is correct, but details on cycle accuracy are wrong https://gbdev.io/pandocs/Timer_Obscure_Behaviour.html
* sound implementation is not very accurate, it sounds okish.
* many "bugs" are not emulated, like skipping an instruction after halt, and the oam corruption bug. As well as vram access while the video is accessing it. None of these really impact the goal of BadBoy
* battery backed sram is not saved
* mbc5 is assumed. Which is usually backwards compatible with older mbc, except for "buggy" details.
* no link cable emulation
* Many "read only" registers are not read only, as well as many "always high" bits not properly set.
