Welcome to the wr841n-bootloader wiki!

# Changes from GPL source
## Remove unnecessary files
``` bash
rm -r apps ap143-2.0/apps ap143-2.0/linux filesystem kernel_modules pb92 web_server rootfs.* webs images
find ./util -mindepth 1 -name lzma -prune -o -exec rm -rf {} +
find ./ap143-2.0/boot/u-boot/cpu/ -mindepth 1 -name mips -prune -o -exec rm -rf {} +
```