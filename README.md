# OpenWrt for ipTIME BE7200M / BE7208M

Unofficial OpenWrt builds for the **ipTIME BE7200M** and **ipTIME BE7208M** Wi-Fi 7 routers (MediaTek MT7988D).

한국어: [README.ko.md](README.ko.md)

> [!WARNING]
> This is a community build, not an official OpenWrt release. It is not supported by OpenWrt or by ipTIME (EFM Networks). Flashing third-party firmware may void your warranty and can leave the device unbootable. You do this at your own risk.

## Hardware

| | BE7200M | BE7208M |
|---|---|---|
| SoC | MediaTek MT7988D (3x Cortex-A73) | same |
| RAM / Flash | 512 MB DDR4 / 128 MB SPI-NAND | same |
| Wi-Fi | MediaTek MT7992, 2.4 GHz 4x4 + 5 GHz 5x5 | same |
| WAN | 1x 2.5G (SoC internal PHY) | same |
| LAN | 4x 2.5G (Realtek RTL8372N) | 4x 1G (ports 1-4, MT7988 internal switch) + 4x 2.5G (ports 5-8, Realtek RTL8372N) |
| USB | 1x USB 3.0 | same |

The two models share the same board. LAN port names follow the numbers printed on the case (`lan1`-`lan4` on BE7200M, `lan1`-`lan8` on BE7208M).

## Status

| Feature | Status |
|---|---|
| WAN (2.5G) | Works |
| LAN, all ports | Works (2.5G link checked on the BE7200M) |
| Wi-Fi 2.4 GHz / 5 GHz (AP) | Works |
| LEDs (status, 2.4G, 5G, ports) | Work |
| Reset button | Works (short press: reboot, long press: factory reset) |
| Hardware flow offloading (IPv4 NAT) | Works, enabled by default |
| Dual boot (both slots are written) | Works |
| LuCI | Included |
| Failsafe mode | Works, on `lan1` only |
| WPS | Not supported (the button is used as reset only) |
| USB 3.0 storage (exFAT, ext4, NTFS, FAT) | Works |
| 160 MHz, DFS channels | Not tested |
| IPv6 flow offloading | Not tested |

> [!IMPORTANT]
> The Realtek RTL8372N switch has no driver in mainline Linux or OpenWrt. These builds package the out-of-tree driver from [airjinkela/rtl837x-dsa-driver](https://github.com/airjinkela/rtl837x-dsa-driver). This is the reason the BE7200M cannot be submitted to official OpenWrt yet. The driver relies on the switch setup done by the stock bootloader.

## Files

Each release has two images per model:

| File | Purpose |
|---|---|
| `openwrt-iptime_<model>-squashfs-factory-rNN.bin` | Installer. Upload this in the bootloader recovery page. It has LuCI but **no Wi-Fi**. |
| `openwrt-iptime_<model>-squashfs-sysupgrade-rNN.bin` | The real system. Flash this from the installer, and use it for later upgrades. |

Use the files for your exact model. The recovery page rejects an image built for the other model.

Check the SHA256 of the downloaded files against `SHA256SUMS` before flashing.

## Installation

You need a PC with a wired network port and an Ethernet cable. Nothing has to be opened or soldered.

> [!CAUTION]
> Installing OpenWrt erases the stock firmware and all settings. Do not cut power while an upload or flash is in progress.

1. Download the `factory` and `sysupgrade` images for your model.
2. Set the PC to a static address: IP `192.168.0.100`, netmask `255.255.255.0`.
3. Connect the PC to a **2.5G LAN port** of the router (BE7200M: any LAN port, BE7208M: ports 5-8).
4. Enter the bootloader recovery mode:
   1. Unplug the power.
   2. Hold the reset button and plug the power back in.
   3. The status LED turns on, then blinks. Keep holding.
   4. When the LED stops blinking and stays on, release the button.
5. Open `http://192.168.0.1` in a browser and upload the **factory** image. Wait until the page reports success and the router reboots. This can take a few minutes.
6. Set the PC back to automatic addressing (DHCP). The installer comes up at `http://192.168.1.1` (user `root`, no password). Wi-Fi is not available at this stage.
7. Recommended: back up the flash now (see [Backup](#backup)).
8. In LuCI, go to **System → Backup / Flash Firmware → Flash new firmware image**, select the **sysupgrade** image, untick **Keep settings**, and flash.
9. After the reboot, OpenWrt is at `http://192.168.1.1`. Set a password and configure Wi-Fi. Wi-Fi is disabled by default.

Installing from the stock web interface is not supported.

If the recovery page shows "Upgrade failed", power-cycle the router without holding reset. The stock firmware in the other slot is untouched and boots normally.

### Backup

The installer includes `nanddump`. A backup of the `Factory` partition is worth keeping: it holds the Wi-Fi calibration data and the MAC addresses of your unit.

On the router (SSH to `root@192.168.1.1`):

```sh
cd /tmp
for n in 0:BL2 1:u-boot-env 2:Factory 3:FIP 4:ubi; do nanddump --bb=dumpbad -f mtd${n%%:*}-${n#*:}.bin /dev/mtd${n%%:*}; done
sha256sum mtd*.bin
```

On the PC:

```sh
scp -O root@192.168.1.1:/tmp/mtd*.bin .
```

Compare the checksums on both sides. `/tmp` is in RAM, so copy the files before you reboot or flash.

> [!CAUTION]
> Keep these files private. They contain data that is unique to your device. Never upload them to a public place.

## Upgrading

Flash a newer `sysupgrade` image from LuCI (**System → Backup / Flash Firmware**) or with `sysupgrade` on the command line. Do not use `sysupgrade -F`.

## Returning to stock firmware

OpenWrt grows the `rootfs_data` volume to fill the flash, which leaves no room for the stock image. Remove that volume first.

1. Download the stock firmware for your model from the ipTIME website.
2. Enter OpenWrt failsafe mode:
   1. Connect the PC to **LAN port 1** and set it to IP `192.168.1.2`, netmask `255.255.255.0`.
   2. Power the router on **without** holding the reset button.
   3. When the status LED starts blinking, press the reset button a few times. The LED blinks very fast once failsafe is active.
3. Connect with `ssh root@192.168.1.1` and run:

   ```sh
   ubirmvol /dev/ubi0 -N rootfs_data
   ```

   This erases all OpenWrt settings.
4. Unplug the power. Do not boot OpenWrt normally in between.
5. Enter the bootloader recovery mode as in [Installation](#installation), steps 2-4.
6. Upload the **stock firmware** at `http://192.168.0.1` and wait for the reboot. The stock interface is at `http://192.168.0.1`.

The same `rootfs_data` removal is needed if you want to use the recovery page again on a router that already runs OpenWrt.

## Notes and known limitations

- The reset button is exposed on the case. A short press reboots the router.
- Hardware flow offloading is enabled by default on these builds. Stock OpenWrt leaves it off. You can change it in **Network → Firewall**.
- Failsafe mode is reachable only on `lan1`.
- The installer (`factory`) image is intentionally small. The bootloader recovery page can only take a kernel of about 9.9 MB on a router whose two firmware slots are both in use.
- The bootloader marks a slot invalid after three warm reboots without a cold boot. OpenWrt clears that mark on every successful boot, and both slots hold the same image, so this is not visible in normal use.

## What was tested

| | BE7200M | BE7208M |
|---|---|---|
| Recovery-page install with the release files | Tested | Tested |
| Install starting from stock firmware | Tested (stock 16.016) | Tested (stock 16.016) |
| Return to stock firmware | Tested (stock 16.016) | Tested (stock 16.016) |
| Serial console during development | Used | Not used (never opened) |

## Source and building

- Source: [junkim0215/openwrt](https://github.com/junkim0215/openwrt), branch `be7200m`. Each release is built from the tag `be7200m-rNN`. The tag and commit are listed in the release notes.
- The release number `rNN` is the number of commits on top of the OpenWrt base revision, as shown in the version string (`r38517+NN-ef37e5ba83`).
- The branch also carries the ipTIME BE5100plus support commits, which are under review for official OpenWrt.
- Every release attaches the `diffconfig` files used for the `sysupgrade` and `factory` builds, `feeds.conf.default`, and `feeds.buildinfo`.

```sh
git clone https://github.com/junkim0215/openwrt.git
cd openwrt
git checkout be7200m-rNN
./scripts/feeds update -a && ./scripts/feeds install -a
cp /path/to/diffconfig-release .config
make defconfig
make -j$(nproc)
```

## Other ipTIME devices

- [ipTIME BE5100M](https://github.com/junkim0215/iptime-be5100m-openwrt) (Airoha AN7563)
- [ipTIME BE3600plus](https://github.com/junkim0215/iptime-be3600plus-openwrt) (Airoha AN7563)
- [ipTIME BE5100plus](https://github.com/junkim0215/iptime-be5100plus-openwrt) (MediaTek MT7987, preview until official OpenWrt support)

## Credits

- [OpenWrt](https://openwrt.org) and its MediaTek Filogic target
- [airjinkela/rtl837x-dsa-driver](https://github.com/airjinkela/rtl837x-dsa-driver) for the RTL8372N DSA driver

## License

The documentation in this repository is released under the MIT License. See [LICENSE](LICENSE).

The firmware images attached to the releases are builds of OpenWrt. They are covered by the licenses of their components (mostly GPL-2.0, including the Linux kernel), not by the MIT License. The corresponding source is the tagged commit in [junkim0215/openwrt](https://github.com/junkim0215/openwrt).
