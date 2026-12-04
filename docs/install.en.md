# Installation

[Project home](../README.en.md) · [简体中文](install.md)

| Layout | Actions artifact | Partitions |
| --- | --- | --- |
| Void only | `void-sheng-userdata-<profile>` | Root on `userdata`, U-Boot in both boot slots |
| Android / Void | `void-sheng-linux-<profile>` | Android slot A with `userdata`, Void slot B with the dedicated `linux` partition |

Use the boot and root images from one successful run. Extract the artifact and run `sha256sum -c SHA256SUMS`. For the first hardware test, choose `tty`. [Build and download](build.en.md)

You need an unlocked Xiaomi Pad 6S Pro and Android platform-tools. Back up your data and the boot slots you intend to replace. In bootloader fastboot, verify the device with `fastboot devices`, `fastboot getvar product` and `fastboot getvar current-slot`. The product should be `sheng`. Use `-s SERIAL` if multiple devices are connected. Check the target partition can fit the expanded sparse image.

## Void only

This erases Android user data and replaces both boot slots.

```sh
fastboot getvar partition-size:userdata
fastboot erase dtbo_a
fastboot flash boot_a uboot-userdata.img
fastboot erase dtbo_b
fastboot flash boot_b uboot-userdata.img
fastboot erase userdata
fastboot flash userdata rootfs-userdata-tty.img
fastboot reboot
```

## Android / Void dual boot

Confirm Android boots from slot A and the tablet has a dedicated `linux` partition you can overwrite. If you need to prepare that partition, consult the same-device guide. The commands replace slot B's boot chain and the old Linux root. [Partitioning and slot layout](https://github.com/Murkiness4095/nixos-sheng/blob/main/docs/dual-boot.en.md)

```sh
fastboot getvar partition-size:linux
fastboot erase dtbo_b
fastboot flash boot_b uboot-linux.img
fastboot erase linux
fastboot flash linux rootfs-linux-tty.img
fastboot set_active b
fastboot reboot
```

Select slot `a` from bootloader fastboot to return to Android, or `b` for Void. Check the active slot after an Android OTA. For a desktop image, substitute its profile for `tty` in the filename.

## First boot and verification

Log in as `sheng` with password `sheng`, or use the credentials chosen at build time. Use `passwd` to replace the initial password. Check the mounted root and filesystem size with `findmnt /` and `df -h /`. The first-boot grow step verifies the ext4 root device before resizing.

Use `nmtui` to connect from a TTY. For remote access, change the initial password and then enable SSH with `sudo ln -s /etc/sv/sshd /var/service/`. For a targeted reboot, try `sudo reboot bootloader` or, when a bootable recovery is installed, `sudo reboot recovery`. Record the destination reached, kernel release and image run when reporting hardware results.

## USB maintenance console

Connect the tablet to a computer with a data cable after booting Void. On a Linux host, open the serial device, usually `/dev/ttyACM0`, at 115200 baud. Press Enter and log in with your normal image account. Service logs are stored in `/var/log/sheng-usb-console/`.

## Network troubleshooting

The image account belongs to the `network` group and can run `nmtui` directly. NetworkManager manages DNS through `/etc/resolv.conf`, which links to `/run/NetworkManager/resolv.conf`. If Wi-Fi is connected but websites fail to load, check the following.

```sh
nmcli device status
cat /etc/resolv.conf
getent hosts www.mozilla.org
```

The host needs permission to open the USB serial device. Temporary ACLs may be lost when the cable is reconnected. On a Linux host, grant access to the current user using the actual device name.

```sh
sudo setfacl -m u:"$(id -un)":rw /dev/ttyACM0
```
