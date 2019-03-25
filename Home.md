# Prerequisites

The following packages on debian(-based) systems:
* git
* gcc-arm-linux-gnueabihf
* devscripts
* kernel-package

# Generating Debian image

This repository contains the script **create-medkit.sh** which creates an image called **omnia-medkit.tar.gz**.

This tar.gz is the OS image for Turris Omnia reflash utility. The utility resides in the Turris Omnia rescue system in SPI flash, next to U-Boot. The main system is placed on eMMC drive, which is independent from the SPI flash.

You can enter the rescue system and run re-flash utility by long-pressing of reset button.

When the reset button is depressed the LEDs form a one-bit counter that increases each 2 seconds. The counter indicate the boot mode:
* 1=normal
* 2=snapshot rollback
* 3=factory reset
* 4=re-flash
* 5=rescue shell

LEDs slowly change color from green to red to indicate time to next LED. The resulting boot mode depends on number of LEDs lit at the moment of releasing the reset button.

# Installation of Debian image on Turris Omnia router

It is extremely simple:
* Just take any USB flash.
* Create a msdos disklabel on the disk.
* Create the first partition on the disk.
* Format the partition with ext2/3/4.
* Write the resulting omnia-medkit.tar.gz to the partition. Unmount.
* Plug the USB flash to Turris Omnia.
* Depress reset button and wait until 4 LEDs are lit. Then release.
* Connect serial console and wait for Debian image to boot. It will take 1-2 minutes.

# Adding SFP/PHY autodetection function to U-Boot

Stop U-Boot boot process and modify the environment by the following commands:

`setenv mmcboot 'run selectwan; setenv bootargs \"$bootargs cfg80211.freg=$regdomain\"; btrload mmc 0 0x01000000 boot/zImage @; btrload mmc 0 0x02000000 boot/dtb-wan$wan @; bootz 0x01000000 - 0x02000000'`

`setenv selectwan 'i2c bus 0; i2c mw 0x70 0x0f 0x0f; i2c read 0x71 0x0 1 0x00FFFFF1; setexpr.b sfppin *0x00FFFFF1 \\& 0x10; if test $sfppin -gt 0; then echo PHY; setenv wan phy; else echo SFP; setenv wan sfp; fi'
`

Warning: This can break boot with legacy Debian Image or old (pre 4.0) Turris OS.

If you break boot just stop boot process in U-Boot and run:

`env default -a`

# Dual-booting Debian + TurrisOS

It is also simple:
* Connect to the router.
* Create new subvolume @debian on eMMC BtrFS filesystem.
* Unpack the resulting omnia-medkit.tar.gz .
* Connect a serial console to the router.
* Stop boot in U-Boot.
* Create the following debboot and debbootargs environment variables.
* You can now boot to Debian by stopping boot in U-Boot and issuing a command `run debboot`.

The U-Boot commands for creating the debboot and debootargs:
```
setenv debboot 'setenv bootargs $debbootargs; btrload mmc 0 0x01000000 boot/zImage @debian; btrload mmc 0 0x02000000 boot/dtb @debian; bootz 0x01000000 - 0x02000000'
setenv debbootargs "earlyprintk console=ttyS0,115200 rootfstype=btrfs rootdelay=2 root=b301 rootflags=subvol=@debian,commit=5 rw"
```