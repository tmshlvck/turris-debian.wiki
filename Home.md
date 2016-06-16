# Generating Debian image

This repository contains script **create-medkit.sh** which creates image called **omnia-medkit.tar.gz** - it is the OS image for Turris Omnia reflash utility. The utility is placed in the Turris Omnia rescue system that resides in SPI flash next to U-Boot. You can enter the rescue system and run re-flash utility by long-pressing of reset button.

When the reset button is pressed the LEDs form a one-bit counter that increases each 2 seconds. The counter indicate the boot state:
* 1=normal
* 2=snapshot rollback
* 3=factory reset
* 4=re-flash
* 5=rescue shell

LEDs slowly change color from green to red to indicate time to next LED.

# Installation of Debian image on Turris Omnia router

It is extremely simple:
* Just take any USB flash.
* Create a msdos disklabel on the disk.
* Create the first partition on the disk.
* Format the partition with ext2/3/4.
* Write the resulting omnia-medkit.tar.gz to the partition. Unmount.
* Plug the USB flash to Turris Omnia.
* Depress reset button and wait until 4 LEDs are lit.
* Connect serial console and wait for Debian image to boot. It will take 1-2 minutes.


# Dual-booting Debian + TurrisOS

It is also simple:
* Connect to the router.
* Create new subvolume @debian on eMMC BtrFS filesystem.
* Unpack the resulting omnia-medkit.tar.gz .
* Connect a serial console to the router.
* Stop boot in U-Boot.
* Create the following debboot and debbootargs environment variables.
* You can now boot to Debian by stopping boot in U-Boot and issuing a command `run deboot`.

The U-Boot commands for creating the debboot and debootargs:
```
setenv debboot "setenv bootargs \$debbootargs; btrload mmc 0 0x01000000 boot/zImage @debian; btrload mmc 0 0x02000000 boot/dtb @debian; bootz 0x01000000 - 0x02000000"
setenv debbootargs "earlyprintk console=ttyS0,115200 rootfstype=btrfs rootdelay=2 root=b301 rootflags=subvol=@debian,commit=5 rw"
```