# Usage

The base system installs `iwd` for WiFi management. A nice helper script is provided, `milkv-wifi-setup`, which you can use to connect to a network. `milkv-wifi-setup` also offers the option to apply your WiFi settings at boot, and if chosen, will persist the WiFi MAC address as well (this is normally randomly generated at each boot).

The repo also provides the `impala` and `bluetui` packages for friendly wireless management over SSH connections.

My personal recommendation is to use `milkv-wifi-setup` initially, as it works well in a serial terminal and sets up the `iwd` daemon and WiFi MAC address. Then, once you're connected to WiFi and logged in over SSH, switch to `impala` - it's much more versatile, it looks nicer, and it's just as easy to use.

# Power

Note that since both Bluetooth and Wifi are on the same chip and use the same driver, both will be enabled at the hardware level when either script is enabled. The difference is that the Bluetooth service starts an `hciattach` session as a daemon and loads the `bluetooth` module, the WiFi service does not. Disable both services (or prevent loading the `aic8800_bsp` driver) to keep the wireless chip powered off.

# Boot Warnings

There are some false alarm errors on boot when using the wireless chip, but they don't affect operation. Here's a normal, working boot log:

```
[   22.026658] mmc1: tuning execution failed: -110
[   22.026691] mmc1: error -110 whilst initialising SDIO card
[   23.562645] aicbsp: Device init failed, powering down
[   32.314462] aicbsp: sdio_err:<aicwf_sdio_bus_pwrctl,1498>: bus down
[   33.042238] ieee80211 phy0:
[   33.042238] *******************************************************
[   33.042238] ** CAUTION: USING PERMISSIVE CUSTOM REGULATORY RULES **
[   33.042238] *******************************************************
[   35.749812] Bluetooth: hci0: Opcode 0x2003 failed: -110
```

Despite all of these dmesg errors, this boot did produce a working Wifi+BT system. Don't be fooled.

(actually, I fixed most of this - if you're seeing errors and it works, then just live with it, but my most recent published code should show fewer warnings)