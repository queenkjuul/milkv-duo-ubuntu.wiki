# UARTs

## Duo 256M

**For Duo 256M,** installing the `milkv-arduino` package also installs a device tree overlay which disables UART1 and UART3. For some reason, on the 256M, if Linux has claimed the UARTs, Arduino will stall for up to 5 minutes trying to claim them itself before running the sketch, even if your sketch does not use any UARTs (which, it wouldn't -- the UARTs don't work from Arduino on these images anyway). So the cost of using Arduino on a 256M is the loss of UART1 and UART3. If you want to change this, you can run `dtbo disable uarts-disable.dtb` to re-enable the UARTs, at the expense of long-delayed Arduino start times.

## Duo S

**For Duo S,** a similar problem exists for the UARTs, but less severe. The UARTs are still enabled on the Linux side, and Arduino code runs normally, UNLESS you try to use the UARTs in your sketch. Then, it will stall for 5 minutes like the 256M does.

# Security

Look, as far as I'm concerned, it should go without saying, but I am going to say it:

**Do not connect your device to the Internet directly when using the provided Arduino software! That means: Do not plug an ethernet directly between your modem and your Duo!**

If you have a firewall (router) between your modem and your Duo, you're probably fine. Nothing that is exposed is particularly dangerous. An open port allows uploading arbitary binary files to exactly one physical location, `/lib/firmware/arduino.elf`. This binary is run by default ONLY by the secondary core of the Duo. It has no access to networking, and at least as of current year (2026) it also can't even access serial ports or SPI or I2C or anything else.

As of May 2026 (ahem) you have far greater risks from the Linux kernel itself than from leaving this Arduino service alive on the internet*

*Maybe. I think. I'm not an expert. Also, what a time to be alive, eh?

Anyway, in general: Don't worry about it. Unless you're doing something weird! In which case, you better know what you're doing. And by that I mean, run `systemctl disable milkv-arduino` and manually copy compiled sketches to `/lib/firmware` and use the `milkv-arduino` CLI tool to manage them. 

The `milkv-arduino` CLI tool is itself safe. It's only the `milkv-arduino` systemd service which carries any risk.

# Kernel Remoteproc Module

If customizing the kernel, bear in mind that if you build the C906L remoteproc driver into the kernel (instead of building it as a module), then it will load too early to access the SD card, and fail to start the sketch at boot time. You'd need to build the sketch into an initramfs in order for that to work.

# Arduino IDE Setup

1. Download and install the Arduino IDE
2. Go to File > Preferences
3. Paste this URL into the "Additional boards manager URLs" box: `https://github.com/queenkjuul/sophgo-arduino/releases/download/v0.2.9-qkj/package_sg200x_index.json` (note: better to go to [the releases page](https://github.com/queenkjuul/sophgo-arduino/releases) and copy the link to the latest json file instead)
   <img width="1524" height="1039" alt="image" src="https://github.com/user-attachments/assets/7e10fa13-fee0-4fde-a25c-169a79f012d6" />
4. Go to Tools > Boards > Board Manager, search for "sg" and click "install" on the "SG200X by Sophgo" package, with the "0.2.9-qkj" version number
   <img width="742" height="581" alt="image" src="https://github.com/user-attachments/assets/4a88376a-4b5a-4446-a0ab-30853205c8da" />
5. From the "Select Board" dropdown, locate the IP address of your Duo and select it
   <img width="801" height="744" alt="image" src="https://github.com/user-attachments/assets/d68c5a39-3cc4-4b5a-86a2-2e046f9d20ae" />
6. Search for "duo" in the Boards search box and select your variant
   <img width="1546" height="1161" alt="image" src="https://github.com/user-attachments/assets/c106a33f-efdb-49ad-b0d0-b688ca3550dd" />
7. Go to File > Examples > Basics > Blink
8.  Click the Upload button (the -> arrow in the upper left)
9.  You should see your LED blink!

# Future Support

## Mailbox

The BSP mailbox driver will likely need to be fully rewritten to work with the standard mainline Linux Mailbox drivers, rather than the Sophgo vendor-specific implementation. I'm not totally convinced this would be super hard, but I haven't looked into it either.

## Peripherals

Right now only GPIO and PWM work. I cannot for the life of me figure out why UART and I2C don't work: I've looked at the vendor's Arduino bootloader code, and I don't see it doing anything that I'm not doing too, and I've tried manually poking the registers to enable the devices but have had no luck. I am really not an expert in anything to do with embedded development, this is probably going to need to be investigated by someone else. 
