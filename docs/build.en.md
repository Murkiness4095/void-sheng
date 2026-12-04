# Build and publish

[Project home](../README.en.md) · [简体中文](build.md)

Run [Build Void Sheng (single boot)](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-single.yml) for a Void-only installation on `userdata`, or [Build Void Sheng (dual boot)](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-dual.yml) for Android and Void on a dedicated `linux` partition. **Build Void Sheng image (reusable)** contains the shared implementation and runs when called by one of those entry points.

Select `main` in **Run workflow**. Download `void-sheng-<partition>-<profile>` from the completed run. It contains U-Boot, the sparse root image and `SHA256SUMS`. [Installation](install.en.md)

| Input | Default | Purpose |
| --- | --- | --- |
| `profile` | `tty` | Choose `tty`, `kde`, `gnome`, `niri` or `umbriel` |
| `username` | `sheng` | Image login account |
| `password` | `sheng` | Image login password. This value appears in run metadata |
| `use_custom_password` | Off | Use Actions secret `SHENG_IMAGE_PASSWORD` in place of the form password |

Pushes to `main` build the dual-boot TTY image and publish the signed XBPS device repository to GitHub Pages after a successful build. PRs build the dual-boot TTY image for checks. Manual runs can select any profile in either layout.

Both layouts share the kernel payload, compiler cache and native desktop packages. U-Boot is cached by target partition and pinned upstream revision. Void userspace packages are refreshed during each build. Branches can restore their own caches and the default branch's caches. A PR can also restore from its base branch. A cache written by a PR belongs to its merge ref and can be restored by reruns of that PR. [GitHub Actions cache scope](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#restrictions-for-accessing-a-cache)

The temporary U-Boot transfer artifact is deleted after the image job downloads it. All flashing files are included in the complete image bundle. An `internal-uboot-…` artifact may appear while the run is in progress.
