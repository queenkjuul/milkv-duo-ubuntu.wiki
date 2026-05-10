# Setting Pinmux

There are two ways to manage pinmux configuration:

## `duo-pinmux` CLI tool from Milk-V

`duo-pinmux`, as provided by Milk-V, is also included in the system image. You can use it to reconfigure pins - all of the Duo S's hardware is exposed to the kernel via the device tree, but some of it may not work until you set the pins correctly. For example, to use `I2C4` via pins `B20` and `B21`, you must set pins `B20` and `B21` appropriately with `duo-pinmux`. After that, the `/dev/i2c-*` devices will work (you may need to `modprobe i2c-dev` first). Note that just because the `/dev/*` node appears, doesn't mean it works - you need to set the pins correctly. Only `/dev/ttyS0` (the boot console) and `/dev/ttyS4` (the bluetooth UART) are guaranteed to work at boot.

## Setting pinmux at boot with device tree overlays

You can also use device tree overlays to set pinmux configurations at boot time. Here's an example `dts` file:

```dts
/dts-v1/;
/plugin/;

// You must include the board-specific 
// pinmux map if using the PINMUX() macro
#include <pinctrl-duo256m.h>

&{pinctrl} {
  st7789_pins: st7789-pins {
    st7789-cfg {
      // the number determines the function.
      // 3 is usually GPIO, but use the duo-pinmux tool
      // to confirm for each targeted pin
      pinmux = <PINMUX(GP2, 3)>,
                <PINMUX(GP3, 3)>;
      bias-pull-up;
      drive-strength-microamp = <10800>;
      power-source = <3300>;
    };
  };
};

&spi2 {
  status = "okay";
  #address-cells = <1>;
  #size-cells = <0>;
  pinctrl-names = "default";
  pinctrl-0 = <&st7789_pins>;
};
```

You can use the `milkv-dt-overlays` package in this repo to easily compile such an overlay:

    dtbo install spi2-pinmux.dts

[See the `milkv-dt-overlays` docs for more info](./milkv-dt-overlays/README.md)

# Pinout Chart

## Duo S

Refer to the pinout chart below - the labels don't map 1:1 with the actual command options - use `duo-pinmux -l` for all of the valid options.

__WARNING:__ the below chart has some mistakes, trust the output of duo-pinmux over the graphic. At minimum, I2C4_SDA and I2C4_SCL are swapped.

![chart of the duo s pinout](https://milkv.io/duo-s/duos-pinout.webp)

## Duo 256M

![chart of the duo 256m pinout](https://milkv.io/duo/duo-pinout.webp)
