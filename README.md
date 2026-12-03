# Void Sheng

小米平板 6S Pro（sheng）的 Void Linux aarch64 glibc + U-Boot 移植。首版是 TTY 镜像，使用 runit 和 XBPS。

## GitHub Actions

`Build Void Sheng` 在 GitHub ARM64 runner 上编译内核、打包 XBPS 仓库，再生成 ext4 Android sparse rootfs 和对应分区布局的 U-Boot 镜像。手动运行时可选 `linux`（双系统）或 `userdata`（单系统）。下载 `void-sheng-<布局>-tty`，校验包内 `SHA256SUMS`。

首版尚待真机验收。双系统先核对 Android A 槽和专用 `linux` 分区，备份数据及启动槽。刷写步骤参考 [arch-sheng 安装说明](https://github.com/Murkiness4095/arch-sheng/blob/main/docs/install.md)，使用本次 CI 生成的对应布局产物。单系统镜像写入 `userdata` 会清除 Android 数据。

TTY 用户名和初始密码均为 `sheng`，首次登录强制改密。镜像默认启用 NetworkManager，SSH 服务需改密后手动启用。

## 更新

官方 Void 用户态用 `sudo xbps-install -Su` 更新。CI 另生成含 `linux-sheng` 和 `sheng-firmware` 的 `xbps-repository` artifact。开发期间可解压到设备并通过 `sudo xbps-install -R /绝对路径/repository -Su` 合并更新。未签名的 CI artifact 只用于本地测试。

更新配置阶段生成同版本的 Image、DTB、initramfs 和模块，再切换 extlinux 配置。已有可用条目会保留在 U-Boot 菜单中。部署失败后可运行 `sudo xbps-reconfigure -f linux-sheng` 重试。改动内核或部署脚本时需递增 `scripts/sources` 中的版本或修订号。
