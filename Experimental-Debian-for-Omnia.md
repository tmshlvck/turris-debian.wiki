# Experimental branch

This is outdated (2021): Both Omnia and MOX images are now based on upstream kernel. The only custom part
for Omnia is the DT. SFP is supported by the mainline driver.

## Existing features

* Kernel based on current Linus' master with few Omnia-specific patches that are on their way to upstream
* Upstream DSA switch driver for Marvell 88E6176 instead of OpenWRT's driver
* /etc/network/interface with br0 configured for the switch

## Planed features

* SFP (?, perhaps using Phylink drivers...)

## Download

http://aule.elfove.cz/~brill/omnia-debian/experimental/