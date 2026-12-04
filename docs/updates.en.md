# Updates and kernel rollback

[Project home](../README.en.md) · [简体中文](updates.md)

Images built from `main` include the official Void repositories and the signed device repository. Run `sudo xbps-install -Su` to update them together. The device repository key fingerprint is `b6:0e:3b:d8:fa:8c:c2:23:24:a1:af:b8:97:32:23:14`. [Published XBPS index](https://murkiness4095.github.io/void-sheng/xbps/aarch64-repodata)

When XBPS configures an updated kernel, it deploys a matching Image, DTB, modules and initramfs before switching the extlinux configuration. If deployment fails, run `sudo xbps-reconfigure -f linux-sheng` to retry.

If the new kernel fails to boot, use the tablet buttons at the U-Boot menu to choose the entry marked `fallback`. Check the running release with `uname -r`. The older kernel and its modules boot together. Installed userspace and firmware stay at their XBPS versions.

Extract the `xbps-repository` Actions artifact on the device to test development packages with `sudo xbps-install -R /absolute/path/to/repository -Su`. Bump [kernel-sources](../scripts/kernel-sources) when changing the kernel or its deployment scripts. The auxiliary desktop package versions are in [desktop-sources](../scripts/desktop-sources).

## Rolling updates for fork-built images

With the current workflow, building a fork from a branch named `main` also installs this project's device repository and public key into the image. The repository URL is fixed to `https://murkiness4095.github.io/void-sheng/xbps`. After flashing and connecting to the network, update both official Void packages and this project's device packages with:

```sh
sudo xbps-install -Su
```

This allows users to build their own images and continue receiving this project's updates. Modified packages with the same names in a fork may later be replaced by versions from this project's repository. Repository inclusion on other branches and PR builds depends on `SHENG_USE_REPOSITORY`. The current workflow sets it to true only for `refs/heads/main`.

### Maintaining an independent device repository

To publish updates independently, configure all of the following.

1. Enable GitHub Pages for the fork and select GitHub Actions deployment.
2. Generate an XBPS RSA signing key and store the private key in the Actions secret `SHENG_XBPS_SIGNING_KEY`.
3. Export its public key as an XBPS trusted-key plist, commit it under `keys/`, and update `public_key` in `scripts/build-image`. The build script checks that the signing key matches this public key.
4. Change the repository URL written to `/etc/xbps.d/20-sheng.conf` by `scripts/build-image` to the fork's Pages repository URL.
5. Confirm that a push to the main branch signs and publishes the index and packages, then test `sudo xbps-install -Su` on a fork-built image.

Forks do not inherit upstream Actions secrets. Without the signing key, image builds can still produce local device packages, but repository publication after a main-branch push fails its signature checks. The current code does not automatically generate signing keys or select a fork-specific repository URL.

Existing installations need a separate migration to the new public key and repository. Verify the new public key through a trusted channel before installing it under `/var/db/xbps/keys/` and changing `/etc/xbps.d/20-sheng.conf`. Rebuilding an image does not change repository settings on devices already installed.

## Confirming a kernel candidate and keeping a rollback default

The menu follows Arch-sheng's current implementation, with a new kernel candidate and one fallback kernel. After booting and checking the new kernel, run:

```sh
sudo sheng-boot confirm
```

After selecting and successfully booting the fallback in U-Boot, make it the default with:

```sh
sudo sheng-boot rollback
```

Reinstalling the same kernel preserves this choice. Installing a different version selects the new candidate and keeps a fallback. Use `sudo sheng-boot retry` to try the current candidate again. Retry failed boot entry deployment with `sudo sheng-boot install`. Calling the script without arguments still performs installation.

Installation retains the candidate, fallback and running kernel files and modules, and removes other Sheng kernel versions. Confirmation state prevents consecutive updates from displacing a usable fallback. This new flow still needs update, reboot, confirmation and rollback testing on a Void device.
