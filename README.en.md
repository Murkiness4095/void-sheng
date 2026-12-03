# void-sheng

English · [简体中文](README.md)

Void Linux aarch64 glibc on the Xiaomi Pad 6S Pro (`sheng`), with U-Boot, extlinux, runit and XBPS. Choose a Void-only installation on `userdata` or an Android / Void dual boot with Android on slot A and Void on slot B and the dedicated `linux` partition. Images built from `main` include the signed device repository and support updates through `sudo xbps-install -Su`.

| What you want to do | Start here |
| --- | --- |
| Download, flash or switch systems | [Installation](docs/install.en.md) |
| Choose a desktop or look up shortcuts | [Desktops](docs/desktop.en.md) |
| Check board features and hardware verification | [Sheng hardware](docs/hardware.en.md) |
| Update or roll back a kernel | [Updates and kernel rollback](docs/updates.en.md) |
| Set credentials or understand GitHub Actions | [Build and publish](docs/build.en.md) |

Get images from the [single-boot workflow](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-single.yml) or [dual-boot workflow](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-dual.yml).

The port follows the board kernel and firmware work in [debian-sheng](https://github.com/ianchb/debian-sheng), uses U-Boot from [nixos-sheng](https://github.com/Murkiness4095/nixos-sheng) and takes packaging and desktop integration cues from [arch-sheng](https://github.com/Murkiness4095/arch-sheng) and [Guix-sheng](https://github.com/Murkiness4095/Guix-sheng). See the [first-boot checks](docs/install.en.md#first-boot-and-verification) for device validation.
