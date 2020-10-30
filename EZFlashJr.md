The BadBoy Emulator is currently the only emulator with support to emulate the EZFlashJr flash cart.

To use this you need an SD cart image. You could create one by dumping an existing SD cart. Or use the following linux commands:
``` bash
dd if=/dev/zero of=sd.image bs=1M count=128
echo ',,c;' | sfdisk sd.image
mformat -i sd.image@@1M # (If this gives an error, your mtools package is too old)

git clone https://github.com/daid/ezflashjr.git
mcopy -o -i sd.image@@1M ezflashjr/official/FW5_K1.05RC/ezgb.dat ::/
# Repeat this to load more roms into the image
mcopy -o -i sd.image@@1M ezflashjr/official/FW5_K1.05RC/Update_FW5_7-31.gb ::/
```

Next run BadBoy with:
`BadBoy -e sd.image ezflashjr/stage1/FW5_K1.05RC/stage1.gb` (load the first stage which will load ezgb.dat from the SD image)
Or:
`BadBoy -e sd.image ezflashjr/official/FW5_K1.05RC/ezgb.dat` (directly load ezgb.dat)

Documentation on the workings of the flash cart are located at https://github.com/daid/ezflashjr/tree/master/doc