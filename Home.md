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

# Installation of Debian on Turris Omnia router with mSATA SSD

## Further prerequisites:
* latest u-boot
* mSATA SSD which will be put into slot "CN7" after preparation
* omnia-medkit-date.tar.gz which contains the debian os

_side note: the following procedure is testet with the omnia-medkit-20210609.tar on a turris omnia (black edition)_

## Preparing the mSATA SSD:
list all disks and find the correct SSD device, in this case we use sda
```
fdisk -l
```

format sda to dos table (additionally you can use the option bootable) - **Attention! All data on the selected device will be erased!**
```
cfdisk /dev/sda
```

check the partitions -> the sda device now has the partition sda1
```
lsblk
```

format the created partition to btrfs
```
mkfs.btrfs -f /dev/sda1
```

create a directory and mount the SSD
```
mkdir /mnt/ssd
mount /dev/sda1 /mnt/ssd
```

create the "@" subvol
```
btrfs subvol create /mnt/ssd/@
```

extract the debian files onto the SSD (change your file destination accordingly) and generate a symlink for the boot.scr
```
cd /mnt/ssd/@
tar -xzf /home/omnia-medkit-*.tar.gz
ln -s \@/boot/boot.scr /mnt/ssd/boot.scr
```

delete the boot.scr file and generate a new one
```
cd /mnt/ssd/@/boot
rm boot.scr
nano boot.txt
```

change all the following parameters and save & close the file:
`mmc 0` to `scsi 0:1` and `root=b301` to `root=/dev/sda1`

generate a new boot.csr file and then unmount the SSD
```
mkimage -T script -C none -n boot -d /mnt/ssd/@/boot/boot.txt /mnt/ssd/@/boot/boot.scr
cd
umount /mnt/ssd
```

## Preparing the boot environment and first boot
Boot the Turris Omnia with a connected serial console and prevent it from autobooting (press any key to stop autoboot). Following commands are needed to set the correct boot-order/ directory.
```
setenv boot_prefixes / /boot/ /@/boot/
setenv boot_targets scsi0 mmc0 usb0 pxe dhcp
setenv bootargs 'earlyprintk console=ttyS0,115200 rootfstype=btrfs rootwait root=/dev/sda1 rootflags=subvol=@,commit=5 rw'
saveenv
boot
```

## Checking the installation
* log in with default credentials: root - turris
* use the `mount` command and search for the line "/dev/sda1 on / type btrfs"

If you can find the mentioned line, the installation was **succesfull**.
