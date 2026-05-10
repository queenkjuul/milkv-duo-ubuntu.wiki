### USB

USB drivers are built into the kernel. The `milkv-usb-duos` package contains userspace scripts for switching modes and a systemd unit for setting modes at boot time.

The system is set up for USB CDC NCM by default. This is the modern equivalent of RNDIS; it configures the board as a "USB Ethernet Gadget" and allows you to talk to the board via SSH over USB:

`ssh root@192.168.42.1`

This is the same as the Milk-V default, so you [can use their docs to get set up](https://milkv.io/docs/duo/getting-started/setup), [except for changing the USB IP](#changing-the-usb-gadget-ip-address).

You can switch to Host Mode (USB-A) with:

`milkv-usb-mode host` and then reboot. There are systemd services that handle the initialization. If you disable those, use `milkv-usb-init` to set things up after boot.

#### Changing the USB gadget IP address

__Note that these instructions differ from the Milk-V docs__

You can edit `/etc/systemd/network/10-usb0.network` to set the IP. You should keep the `/24` unless you know what you're doing. The USB gadget gets the fist IP (`192.168.42.1`) and each client (so likely just the one host PC) will get a random address in the  `192.168.42.x` range.

```yaml
      addresses:
        - 192.168.42.1/24
```

#### Windows Internet Connection Sharing

1. Click Network icon in system tray on the Windows host
2. Click "Network and Internet Settings"
3. Click "Change Adapter Options"
4. Right-click your default internet interface (probably your Wifi or Ethernet, but if you use Hyper-V, then you want "vEthernet (Hyper-V LAN Bridge)"), go to Properties
5. Go to the Sharing tab
6. Click the "Allow other network users to connect to the internet..." checkbox
7. In the drop-down, select your USB NCM connection
8.  Click OK
9.  Right-click the USB NCM connection and go to Properties
10. Select "Internet Protocol Version 4 (TCP/IP)" and click Properties
11. Change the IP address to `192.168.42.137` and click OK

Note that the network must be set as "Private" on the Windows side for this to work. You can check from an administor powershell:

```powershell
Get-NetworkConnectionProfile
```

If it is not `NetworkCategory: Private`, then run

```powershell
Set-NetConnectionProfile -InterfaceIndex XX -NetworkCategory Private
``` 

where `XX` is the index listed from `Get-NetworkConnectionProfile`
