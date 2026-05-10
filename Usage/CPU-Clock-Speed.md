[Despite these SoCs being advertised as 1GHz CPUs, the stock bootloader configuration sets the clock to 850MHz.](https://www.eevblog.com/forum/microcontrollers/a-couple-questions-about-milk-v-duo-boards/msg5555591/#msg5555591) The FSBL code has an "overdrive" mode which is not enabled by default and which increases the CPU speed to 1050MHz. In this distribution, a patch has been applied to the FSBL configuration which enables this flag, so the default images (starting with 7.0-rc7) will run at 1050MHz out of the box. I've found this to be perfectly stable, and without the chip getting hot.

FSBL builds of both varieties will be made available, so you can choose which you want, but the pre-built images will ship the overdrive mode.

The clock is set via the register at `0x3002908`. Note that these values are bitmasks, not integers. I haven't actually worked out the exact formula for changing values, but these 4 are named explicitly in the code:

```ini
0x00408101=800MHz
0x00448101=850MHz # vendor default
0x05508101=1000MHz
0x05548101=1050MHz # this distribution default
```

You can thus change the CPU speed on the fly from userspace using `devmem2`:

```sh
# e.g. devmem2 0x3002908 w 0x05548101
devmem2 0x3002908 w <SPEED>
```