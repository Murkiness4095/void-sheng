# Updates and kernel rollback

[Project home](../README.en.md) · [简体中文](updates.md)

Images built from `main` include the official Void repositories and the signed device repository. Run `sudo xbps-install -Su` to update them together. The device repository key fingerprint is `b6:0e:3b:d8:fa:8c:c2:23:24:a1:af:b8:97:32:23:14`. [Published XBPS index](https://murkiness4095.github.io/void-sheng/xbps/aarch64-repodata)

When XBPS configures an updated kernel, it deploys a matching Image, DTB, modules and initramfs before switching the extlinux configuration. If deployment fails, run `sudo xbps-reconfigure -f linux-sheng` to retry.

If the new kernel fails to boot, use the tablet buttons at the U-Boot menu to choose the entry marked `fallback`. Check the running release with `uname -r`. The older kernel and its modules boot together. Installed userspace and firmware stay at their XBPS versions.

Extract the `xbps-repository` Actions artifact on the device to test development packages with `sudo xbps-install -R /absolute/path/to/repository -Su`. Bump [kernel-sources](../scripts/kernel-sources) when changing the kernel or its deployment scripts. The auxiliary desktop package versions are in [desktop-sources](../scripts/desktop-sources).
