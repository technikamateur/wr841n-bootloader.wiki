# Solder a 3 pin header to GND, RX, TX
<img src="https://github.com/user-attachments/assets/2cd1637c-b8d8-4c26-b85e-34d65ecaa761" width="512">

Source: https://github.com/chankruze/TL-WR841N-v11/blob/master/Back%20To%20Original%20Firmware.md

# USB-to-TTL
I recommend a [CP2102](https://www.silabs.com/interface/usb-bridges/classic/device.cp2102?tab=specs) USB-to-TTL adapter. Out-of-the-Box support under Linux. Connect it to the Board RX <-> TX and vice versa. [https://github.com/tio/tio](tio) works really well and can be installed from the official Debian repos via

`apt install tio`

Afterward run `tio --list` to list all USB-to-TTL devices and connect with `tio <device>`.

Now you can power up your router and watch the output. A console can be obtained by entering `tpl` **before** the bootloader loads the kernel:

``` bash
Autobooting in 1 seconds
## Booting image at 9f020000 ...
   Uncompressing Kernel Image ... 

```