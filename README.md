# void-sheng

[English](README.en.md) · 简体中文

小米平板 6S Pro（`sheng`）的 Void Linux aarch64 glibc + U-Boot 移植。系统使用 runit、XBPS 和 extlinux，提供单系统与 Android / Void 双系统镜像。

单系统使用 `userdata`，双系统保留 Android A 槽，由 Void 使用 B 槽与独立的 `linux` 分区。主分支镜像预配签名的设备软件源，安装后用 `sudo xbps-install -Su` 更新系统。

| 你要做什么 | 从这里开始 |
| --- | --- |
| 选镜像、刷机或切换 Android | [安装指南](docs/install.md) |
| 选桌面、查快捷键或设置输入法 | [桌面配置](docs/desktop.md) |
| 查设备功能和真机验收项 | [Sheng 设备功能](docs/hardware.md) |
| 滚动更新、回退或修复内核 | [滚动更新与内核回退](docs/updates.md) |
| 自定义账号密码、查看 CI 与缓存 | [构建与发布](docs/build.md) |

镜像从 GitHub Actions 下载。[单系统构建](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-single.yml) · [双系统构建](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-dual.yml)

板级内核和固件参考 [debian-sheng](https://github.com/ianchb/debian-sheng)，U-Boot 复用 [nixos-sheng](https://github.com/Murkiness4095/nixos-sheng)，镜像布局、桌面配置及更新流程参考 [arch-sheng](https://github.com/Murkiness4095/arch-sheng) 和 [Guix-sheng](https://github.com/Murkiness4095/Guix-sheng)。镜像通过 CI 后仍需实机验收，见[首次启动与验收](docs/install.md#首次启动与验收)。
