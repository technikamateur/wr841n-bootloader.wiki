Welcome to the wr841n-bootloader wiki!

# Changes from GPL source
TP-Link publishes all code under GPL license on the webpage: https://www.tp-link.com/us/support/gpl-code/

## Remove unnecessary files (kernel/wireless stuff)
``` bash
# unrelated to bootloader
rm -r apps ap143-2.0/apps ap143-2.0/linux filesystem kernel_modules pb92 web_server rootfs.* webs images

# unrelated to bootloader
find ./util -mindepth 1 -name lzma -prune -o -exec rm -rf {} +

# unused cpu arch
find ./ap143-2.0/boot/u-boot/cpu/ -mindepth 1 -name mips -prune -o -exec rm -rf {} +

# unused libs
cd ap143-2.0/boot/u-boot && rm -r lib_i386 lib_m68k lib_microblaze lib_nios lib_nios2 lib_ppc lib_blackfin lib_arm

# more unused stuff
cd ap143-2.0/boot/u-boot && rm -r dtt nvram_mngr fs examples disk

# unused boards
find ap143-2.0/boot/u-boot/board -mindepth 1 \( -name ar7240 -o -name atheros \) -prune -o -exec rm -rf {} +

# u-boot tools
cd ap143-2.0/boot/u-boot/tools && rm -r bddb scripts updater gdb env easylogo
```