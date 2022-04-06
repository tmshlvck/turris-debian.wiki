# The big issue

The Atheros/Qualcomm based WiFi cards that were built in to the first few (at least 3) production runs of Turris Omnia routers were models with `00` regulatory domain written in the NIC EPROM. This applies to both 2.4 GHz only NIC (Qualcomm Atheros AR9287 Wireless Network Adapter) - the short mPCI-Express card and the 2.4/5 GHz NIC (Qualcomm Atheros QCA986x/988x 802.11ac Wireless Network Adapter) - the long mPCI-Express.

It was not a problem for the first few releases of Debian for Turris because the kernel driver allowed to override the regulatory domain from userspace using `iw reg set CZ` or whatever reg domain was appropriate. And we had own kernel package anyway so later I just took the OpenWRT patches.

However since Debian Bullseye I replaced the custom kernel with the upstream one that contains the upstream work that locked out the userspace change of the regulatory domain. Even worse it seems that it treats the EPROM values in the 2.4/5 GHz card in the manner that actually merges multiple restrictions together and in the end the 5GHz band can not be used for AP at all.

The symptoms of this behavior seem to be these `dmesg` messages:
```
[   17.675417] ath: EEPROM regdomain sanitized
[   17.675425] ath: EEPROM regdomain: 0x64
[   17.675428] ath: EEPROM indicates we should expect a direct regpair map
[   17.675435] ath: Country alpha2 being used: 00
[   17.675438] ath: Regpair used: 0x64
```

# Solutions - WIP

There are numerous guides how to overcome this either by re-building the `ath.o` module (https://github.com/twisteroidambassador/arch-linux-ath-user-regd/issues/1) or simply by taking the OpenWRT patch https://gist.github.com/renaudcerrato/02de8b2e8dc013bc71326defd2ef062c/raw/a2db325e520e6442c8c12f7599d64ac1b7596a3e/402-ath_regd_optional.patch

For the time being I went down the easiest but slow route:
* unpack the current `omnia-medkit-<date>.tar.gz`
* setup binfmt-misc in the distro to properly execute qemu-static for armhf (this depends on the distro, I used this link to setup my Fedora: https://github.com/junaruga/fedora-workshop-multiarch/blob/master/02.system/README.md)
* chroot to the unpacked armhf tree: `mount -o bind /proc turris/proc/ ; mount -o bind /dev turris/dev ; mount -o bind /sys turris/sys ; chroot /root/turris /bin/bash`
* Run the following in the Omnia tree
```apt-get install build-essential fakeroot
apt-get build-dep linux`
apt-get source linux
VERSION=$(uname -r)
cd linux-${VERSION%%-*}
wget -O - https://gist.github.com/renaudcerrato/02de8b2e8dc013bc71326defd2ef062c/raw/a2db325e520e6442c8c12f7599d64ac1b7596a3e/402-ath_regd_optional.patch | patch -p1 -b

TODO: Fix the config to add CONFIG_ATH_USER_REGD

fakeroot debian/rules clean
fakeroot debian/rules binary-generic
```
* Then exit the chroot and take the resulting `linux-image-armmp_<version>_armhf.deb` and install it on the Omnia with `dpkg -i <package>.deb`


# Links

* https://medium.com/@renaudcerrato/how-to-build-your-own-wireless-router-from-scratch-part-3-d54eecce157f
* https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel
